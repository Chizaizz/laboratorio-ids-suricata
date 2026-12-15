# laboratorio-ids-suricata
# Laboratorio IDS con Suricata y notificaciones en tiempo real

Laboratorio de detección de intrusiones en una máquina virtual con Ubuntu Server. Usa Suricata como IDS, un script en Python que envía las alertas al celular mediante ntfy y un plan para integrar Wazuh como SIEM.

> Los datos de red de este documento son de ejemplo (`192.168.50.0/24`, `192.168.50.10`, etc.). Sustitúyelos por los de tu propio laboratorio.

## Arquitectura

| Componente | Función | Dónde corre |
|---|---|---|
| Suricata 8.0.3 | Analiza el tráfico y genera alertas (`eve.json`, `fast.log`) | VM del IDS (Ubuntu Server 26.04.1 LTS) |
| `alertas.py` | Lee `eve.json` y envía avisos a ntfy | VM del IDS, como servicio de systemd |
| ntfy | Recibe los avisos y los muestra en el celular | App en el celular y servidor ntfy.sh |
| Kali Linux | Genera tráfico de prueba con Nmap | Otra VM en la misma red |
| Wazuh (pendiente) | SIEM con dashboard web | VM separada, por instalar |

## Red

- **Red doméstica de ejemplo:** `192.168.50.0/24`, con el router en `192.168.50.1`.
- **Adaptador 1 de la VM (`enp0s3`):** tipo **Adaptador puente**, con modo promiscuo en **Permitir todo**. Recibe IP por DHCP y es la interfaz que vigila Suricata.
- **Adaptador 2 de la VM (`enp0s8`):** sin IP, no se usa para el IDS.
- **IP de la VM del IDS (ejemplo):** `192.168.50.10`.

Para que la IP no cambie, crea una reserva DHCP en el router usando la MAC de `enp0s3`.

Conexión a la VM desde Windows:

```powershell
ssh usuario@192.168.50.10
```

Consulta la IP actual con `ip a show enp0s3`.

## Instalación de Suricata

```bash
sudo apt update && sudo apt upgrade -y
apt policy suricata        # debe mostrar Candidate 8.0.3 desde el repositorio oficial
sudo apt install suricata -y
```

En esta versión de Ubuntu no hace falta el PPA `ppa:oisf/suricata-stable`.

### Configuración (`/etc/suricata/suricata.yaml`)

```yaml
vars:
  address-groups:
    HOME_NET: "[192.168.50.0/24]"

af-packet:
  - interface: enp0s3
```

- `HOME_NET` es el rango de la red que se protege, no la IP de la VM.
- La interfaz de `af-packet` debe ser la que tiene IP y recibe el tráfico de la red.

### Reglas

```bash
sudo suricata-update
sudo suricata -T -c /etc/suricata/suricata.yaml -v   # verificar la configuración
sudo systemctl enable --now suricata
sudo systemctl status suricata                        # debe mostrar active (running)
```

`suricata-update` descarga el conjunto Emerging Threats Open a `/var/lib/suricata/rules/suricata.rules`.

## Pruebas de detección

Desde otra VM de la red (Kali):

```bash
nmap -sS 192.168.50.10
nmap -sV 192.168.50.10
```

También puedes lanzar un escaneo de puertos desde un celular con una app como Fing, apuntando a la IP de la VM del IDS.

Para revisar las alertas:

```bash
sudo tail -f /var/log/suricata/fast.log
sudo jq -r 'select(.event_type=="alert") | "\(.timestamp) \(.src_ip) -> \(.dest_ip) \(.alert.signature)"' /var/log/suricata/eve.json | tail -20
```

Suricata registra todo el tráfico en `eve.json`, no solo las alertas. Las conexiones normales aparecen como eventos `flow`, `dns` o `quic`, que no son alertas.

## Notificaciones en el celular (ntfy)

### Configuración

1. Instala la app **ntfy** en el celular.
2. Suscríbete a un topic con un nombre difícil de adivinar, por ejemplo `ids-lab-<cadena-aleatoria>`. Cualquiera que conozca el nombre puede leer los mensajes.
3. Permite las notificaciones de ntfy en los ajustes del celular.

### Script `alertas.py`

El script lee `eve.json` en tiempo real y envía un aviso a `https://ntfy.sh/<TU_TOPIC>` cuando aparece una alerta que cumple los filtros:

- `SEVERIDAD_MAX`: severidad máxima a notificar (1 alta, 2 media, 3 baja).
- `IGNORAR_IPS`: IPs cuyo tráfico se ignora (la VM del IDS, el router).
- `PALABRAS`: palabras clave que debe contener la firma. Una lista vacía avisa de todas.
- `COOLDOWN`: segundos antes de repetir la misma alerta de la misma IP.

Escribe el archivo por SSH con un bloque `cat`, para evitar problemas de sangría al pegar:

```bash
cat > ~/alertas.py << 'EOF'
...contenido del script...
EOF
```

Antes de usarlo, sustituye `TU_TOPIC` por tu topic:

```bash
sed -i 's/TU_TOPIC/tu-topic-aqui/' ~/alertas.py
```

### Servicio de systemd

Para que las notificaciones funcionen con la VM encendida, sin dejar una terminal abierta:

```bash
sudo tee /etc/systemd/system/alertas-ids.service > /dev/null << 'EOF'
[Unit]
Description=Notificaciones de alertas de Suricata por ntfy
After=suricata.service network-online.target
Wants=network-online.target

[Service]
Type=simple
ExecStart=/usr/bin/python3 /home/usuario/alertas.py
Restart=on-failure
RestartSec=5

[Install]
WantedBy=multi-user.target
EOF

sudo systemctl daemon-reload
sudo systemctl enable --now alertas-ids.service
```

Comandos útiles:

```bash
sudo systemctl status alertas-ids.service
sudo journalctl -u alertas-ids.service -f
sudo systemctl restart alertas-ids.service   # tras cambiar el script
```

### Si no llegan notificaciones

1. Comprueba el servicio: `sudo systemctl status alertas-ids.service`.
2. Comprueba que Suricata genera alertas con el comando `jq` de la sección de pruebas.
3. Prueba los filtros temporalmente: `SEVERIDAD_MAX = 3` y `PALABRAS = []`, y reinicia el servicio.
4. Prueba la salida a internet y el topic desde la VM:
   ```bash
   curl -d "prueba desde la VM" https://ntfy.sh/<TU_TOPIC>
   ```
5. En el celular, confirma que la suscripción es al mismo topic y que las notificaciones están permitidas.

Si la VM está apagada o el servicio no está activo, no se envía ningún aviso.

## Acceso a la VM

- **SSH:** recomendado, sobre todo para copiar y pegar desde PowerShell.
- **Telnet:** no se usa, porque envía las credenciales sin cifrar. Comprueba que el puerto 23 está cerrado con `sudo ss -tlnp | grep :23`.

### Recuperar una contraseña olvidada

1. Arranca la VM y abre el menú de GRUB (Shift o Esc).
2. Elige **Advanced options for Ubuntu** → **(recovery mode)** → **root**.
3. Ejecuta:
   ```bash
   mount -o remount,rw /
   passwd usuario
   reboot
   ```

## Visualizar las alertas desde PowerShell

Puedes ver las alertas en una tabla de Windows (`Out-GridView`) sin instalar nada en la VM:

```powershell
ssh usuario@192.168.50.10 "sudo tail -n 500 /var/log/suricata/eve.json" |
  Where-Object { $_ -match '"event_type":"alert"' } |
  ForEach-Object {
    $e = $_ | ConvertFrom-Json
    [pscustomobject]@{
      Hora = $e.timestamp; Origen = $e.src_ip; Destino = $e.dest_ip
      Puerto = $e.dest_port; Firma = $e.alert.signature; Severidad = $e.alert.severity
    }
  } | Out-GridView -Title "Alertas Suricata"
```

## Wazuh (SIEM, pendiente)

Plan:

1. Crear una VM para el servidor de Wazuh (mínimo 8 GB de RAM, 4 vCPU y 50 GB de disco si todo va en una sola VM).
2. Instalar el servidor con el script todo-en-uno de la documentación oficial, comprobando la versión compatible con tu Ubuntu.
3. Instalar el agente en la VM del IDS y añadir `eve.json` como fuente de logs en `/var/ossec/etc/ossec.conf`:
   ```xml
   <localfile>
     <log_format>json</log_format>
     <location>/var/log/suricata/eve.json</location>
   </localfile>
   ```
4. Verificar en el dashboard que el agente aparece como `active` y que llegan las alertas de Suricata.

Suricata se mantiene: Wazuh recibe los logs, pero no detecta el tráfico por sí mismo.

## Pendiente

- Crear reglas propias de Suricata (por ejemplo, avisar de conexiones SSH o de puertos no esperados).
- Añadir un resumen diario de alertas a ntfy.
- Instalar Wazuh en su propia VM.
- Evaluar el modo IPS (bloqueo de tráfico) al final, con acceso a la consola de VirtualBox por si algo falla.
