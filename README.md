# ssh-watch: servidor Linux endurecido con servicio propio en systemd

Proyecto práctico para aplicar lo visto en Administración de Sistemas Linux: **endurecer SSH**, **crear un servicio propio con systemd** y **gestionar sus logs con journald**.

---

## 1. Objetivo

Armar un servidor Ubuntu Server donde:

1. El acceso por SSH está endurecido (solo claves, sin root, usuarios permitidos).
2. Un servicio propio (`ssh-watch`) corre bajo systemd, con un usuario dedicado y sandbox.
3. Ese servicio vigila los intentos fallidos de SSH y los registra en journald con niveles de prioridad.
4. Todo se puede consultar y filtrar con `journalctl`.

## 2. Qué conceptos practico

| Tema | Qué practico |
|---|---|
| SSH | Claves ed25519, `sshd_config.d`, `AllowUsers`, `MaxAuthTries`, validar con `sshd -t` |
| systemd | Unit `.service`, `Restart=`, usuario dedicado, opciones de sandbox, `daemon-reload`, `enable --now` |
| journald | Logs por stdout, prioridades (`<3>`, `<4>`, `<6>`), filtros por unidad/prioridad/tiempo, journal persistente |
| Permisos | Usuario de sistema sin shell, grupo `systemd-journal`, mínimo privilegio |

## 3. Arquitectura

```
 Mi PC (cliente)                     VM Ubuntu Server
 ┌───────────┐   ssh (clave)    ┌─────────────────────────────┐
 │ ssh       │ ───────────────► │ sshd  ──► journald ◄── ssh-watch (systemd)
 └───────────┘                  │            │              │
                                │            ▼              │
                                │      journalctl (consulta)│
                                └─────────────────────────────┘
```

`sshd` escribe sus eventos en journald. `ssh-watch` lee esos eventos, cuenta los fallidos por IP y escribe sus propios logs en journald.

## 4. Entorno

- VM Ubuntu Server (LTS) en VirtualBox
- Red en modo **Adaptador puente** (así la VM tiene IP propia y llego por SSH desde mi PC)
- Mi PC como cliente SSH

---

## 5. Paso a paso

### Paso 1: Preparar la VM y un usuario no-root

Instalé Ubuntu Server y actualicé:

```bash
sudo apt update && sudo apt upgrade -y
ip a        # anoto la IP de la VM
```

Creé mi usuario de trabajo y le di sudo:

```bash
sudo adduser rodrigo
sudo usermod -aG sudo rodrigo
```

### Paso 2: Autenticación por clave

**En mi PC** generé la clave y la copié a la VM:

```bash
ssh-keygen -t ed25519 -C "rodrigo@lab"
ssh-copy-id rodrigo@IP_DE_LA_VM
ssh rodrigo@IP_DE_LA_VM          # confirmo que entra sin pedir la contraseña del usuario
```

> Hasta no confirmar que la clave funciona, **no** deshabilito las contraseñas.

### Paso 3: Endurecer SSH

Para no tocar el archivo principal usé un *drop-in*. El nombre empieza con `00-` a propósito: sshd toma **el primer valor** que encuentra para cada opción, y en Ubuntu otros archivos de `sshd_config.d/` (por ejemplo `50-cloud-init.conf`) pueden dejar `PasswordAuthentication yes`. Con `00-` mi configuración gana.

```bash
sudo nano /etc/ssh/sshd_config.d/00-hardening.conf
```

```
PermitRootLogin no
PasswordAuthentication no
PubkeyAuthentication yes
AllowUsers rodrigo
MaxAuthTries 3
LoginGraceTime 20
X11Forwarding no
```

**Antes de aplicar**, dejé una segunda sesión SSH abierta (por si me equivoco y me quedo afuera) y validé la sintaxis:

```bash
sudo sshd -t                      # sin salida = OK
sudo systemctl reload ssh
```

Verifiqué la configuración **efectiva** (no solo lo que escribí):

```bash
sudo sshd -T | grep -Ei 'permitrootlogin|passwordauthentication|allowusers|maxauthtries|logingracetime'
```

Pruebas desde mi PC:

```bash
ssh root@IP_DE_LA_VM                                        # debe fallar
ssh -o PubkeyAuthentication=no rodrigo@IP_DE_LA_VM          # debe fallar (sin contraseña)
ssh usuariofalso@IP_DE_LA_VM                                # debe fallar
```

Y miré cómo quedó registrado en el servidor:

```bash
journalctl -u ssh -n 20 --no-pager
```

### Paso 4: Journal persistente

Por defecto, en algunas instalaciones el journal vive solo en memoria y se pierde al reiniciar. Lo hice persistente y le puse un tope de espacio:

```bash
sudo mkdir -p /etc/systemd/journald.conf.d
sudo nano /etc/systemd/journald.conf.d/persistente.conf
```

```ini
[Journal]
Storage=persistent
SystemMaxUse=200M
```

```bash
sudo systemctl restart systemd-journald
journalctl --disk-usage
```

### Paso 5: Usuario dedicado para el servicio

El servicio no debería correr como root ni como mi usuario. Creé un usuario de sistema sin shell ni home:

```bash
sudo useradd --system --no-create-home --shell /usr/sbin/nologin sshwatch
```

### Paso 6: El script del servicio

```bash
sudo mkdir -p /opt/ssh-watch
sudo nano /opt/ssh-watch/ssh-watch.sh
```

```bash
#!/usr/bin/env bash
# ssh-watch: cuenta eventos fallidos de SSH por IP y los registra en journald.
# Los prefijos <N> son niveles de prioridad que systemd interpreta:
#   <3> error, <4> warning, <6> info

set -uo pipefail

UMBRAL="${UMBRAL:-3}"
declare -A INTENTOS

PATRON='Failed password|Invalid user|not allowed because|authentication failure|(Connection closed|Disconnected from) (by )?(invalid|authenticating) user'

echo "<6>ssh-watch iniciado (umbral=${UMBRAL} eventos por IP)"

while read -r linea; do
  if [[ "$linea" =~ $PATRON ]] && [[ "$linea" =~ ([0-9]{1,3}\.){3}[0-9]{1,3} ]]; then
    ip="${BASH_REMATCH[0]}"
    INTENTOS[$ip]=$(( ${INTENTOS[$ip]:-0} + 1 ))
    n=${INTENTOS[$ip]}

    if (( n >= UMBRAL )); then
      echo "<4>ssh-watch: ${n} eventos fallidos desde ${ip} (umbral superado)"
    else
      echo "<6>ssh-watch: evento fallido desde ${ip} (${n}/${UMBRAL})"
    fi
  fi
done < <(journalctl -u ssh -f -n 0 -o cat)

# Si llegamos acá, journalctl terminó: es un error y queremos que systemd reinicie el servicio.
echo "<3>ssh-watch: se cortó la lectura del journal"
exit 1
```

Permisos:

```bash
sudo chown -R root:root /opt/ssh-watch
sudo chmod 755 /opt/ssh-watch/ssh-watch.sh
```

Probé el script a mano antes de convertirlo en servicio:

```bash
sudo -u sshwatch -g systemd-journal /opt/ssh-watch/ssh-watch.sh
# (en otra terminal hago un intento fallido de SSH y veo que aparece la línea; Ctrl+C para cortar)
```

### Paso 7: La unit de systemd

```bash
sudo nano /etc/systemd/system/ssh-watch.service
```

```ini
[Unit]
Description=ssh-watch: vigilante de intentos fallidos de SSH
After=ssh.service

[Service]
Type=simple
ExecStart=/opt/ssh-watch/ssh-watch.sh
User=sshwatch
SupplementaryGroups=systemd-journal
Environment=UMBRAL=3
Restart=on-failure
RestartSec=3
SyslogIdentifier=ssh-watch

# Sandbox / mínimo privilegio
NoNewPrivileges=yes
ProtectSystem=strict
ProtectHome=yes
PrivateTmp=yes
PrivateDevices=yes
ProtectKernelTunables=yes
ProtectControlGroups=yes

[Install]
WantedBy=multi-user.target
```

Puntos clave:

- `SupplementaryGroups=systemd-journal` le permite leer el journal sin darle más permisos.
- `Restart=on-failure` + el `exit 1` del script hacen que systemd lo levante si se cae.
- `SyslogIdentifier` fija el nombre con el que aparecen sus logs (`journalctl -t ssh-watch`).
- Las opciones de sandbox reducen lo que el proceso puede tocar.

Activación:

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now ssh-watch
systemctl status ssh-watch
```

Revisé qué tan expuesto quedó el servicio:

```bash
systemd-analyze security ssh-watch.service
```

> Si el servicio no arranca después de agregar una opción de sandbox, la saco y la voy sumando de a una para ver cuál rompe qué.

### Paso 8: Trabajar con los logs en journald

```bash
journalctl -u ssh-watch -f                       # seguir en vivo
journalctl -u ssh-watch -p warning               # solo warning o peor
journalctl -u ssh-watch --since "10 min ago"     # ventana de tiempo
journalctl -u ssh-watch -b                       # desde el último arranque
journalctl -t ssh-watch -o json-pretty -n 1      # un evento completo en JSON (ver PRIORITY, _PID, etc.)
journalctl -u ssh -u ssh-watch --since today     # sshd y mi servicio juntos
```

---

## 6. Pruebas y validación

| # | Prueba | Resultado esperado |
|---|---|---|
| 1 | `ssh root@IP` | Rechazado |
| 2 | Login con contraseña (`-o PubkeyAuthentication=no`) | Rechazado |
| 3 | Usuario inexistente / no listado en `AllowUsers` | Rechazado y registrado en `journalctl -u ssh` |
| 4 | 4 o 5 intentos fallidos seguidos | Aparece el warning `<4>` de ssh-watch al superar el umbral |
| 5 | `sudo kill -9 $(systemctl show -p MainPID --value ssh-watch)` | systemd lo reinicia a los 3 s (`journalctl -u ssh-watch` muestra el nuevo inicio) |
| 6 | `sudo reboot` | El servicio arranca solo y los logs anteriores siguen disponibles (journal persistente) |
| 7 | `systemctl is-enabled ssh-watch` | `enabled` |

**Capturas** (completar con las mías):

- [ ] `sshd -T` con la configuración efectiva
- [ ] Rechazo de root y de contraseña
- [ ] `systemctl status ssh-watch`
- [ ] Warnings en `journalctl -u ssh-watch -p warning`
- [ ] Reinicio automático tras `kill -9`
- [ ] `systemd-analyze security ssh-watch.service`

---

## 7. Lo que aprendí / cosas a tener en cuenta

- **Orden de los drop-ins:** en `sshd_config.d` gana el primer valor leído, por eso `00-hardening.conf`.
- **Validar antes de recargar:** `sshd -t` y una segunda sesión abierta evitan quedarse afuera.
- **`-T` vs. el archivo:** `sshd -T` muestra lo que realmente está aplicado.
- **Prioridades en journald:** el prefijo `<N>` en stdout se convierte en el campo `PRIORITY`, y eso permite filtrar con `-p`.
- **`Restart=on-failure` solo reinicia si el proceso termina con error**, por eso el script sale con `exit 1` si se corta la lectura.
- **Un intento fallido puede generar varias líneas** en el log de sshd (por ejemplo `Invalid user` + `Connection closed`), así que el contador cuenta *eventos*, no intentos exactos.
- **Limitaciones del script:** solo IPv4, los contadores viven en memoria (se pierden al reiniciar) y no bloquea a nadie, solo avisa.

## 8. Mejoras futuras

- [ ] Convertirlo en un `.timer` que emita un resumen por hora
- [ ] Soporte IPv6
- [ ] Reescribirlo en Python o Node/TypeScript, leyendo el journal en JSON (`-o json`)
- [ ] Comparar con `fail2ban` (que además bloquea por firewall)
- [ ] Sumar `ufw` limitando el puerto 22
- [ ] Probar cambiar el puerto de SSH (ojo con `ssh.socket` en Ubuntu reciente)

## 9. Estructura del repo

```
ssh-watch/
├── README.md                      # este documento
├── ssh/
│   └── 00-hardening.conf
├── journald/
│   └── persistente.conf
├── systemd/
│   └── ssh-watch.service
├── src/
│   └── ssh-watch.sh
└── capturas/
```

## 10. Referencia rápida

```bash
# SSH
sudo sshd -t && sudo systemctl reload ssh
sudo sshd -T | grep -i <opcion>

# systemd
sudo systemctl daemon-reload
sudo systemctl enable --now ssh-watch
systemctl status ssh-watch
sudo systemctl restart ssh-watch
systemctl cat ssh-watch
systemd-analyze security ssh-watch.service

# journald
journalctl -u ssh-watch -f
journalctl -u ssh-watch -p warning
journalctl -u ssh-watch --since "10 min ago"
journalctl --disk-usage
```
