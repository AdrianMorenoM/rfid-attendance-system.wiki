<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Wiki — Sistema de Control de Asistencia RFID</h1>
<blockquote>
<p><strong>ITSOEH · Ingeniería en Tecnologías de la Información y Comunicaciones</strong><br>
Servicio Social 2026 · Adrián Moreno Méndez · Asesor: José Martín Oropeza Méndez</p>
</blockquote>
<hr>
<h2>Índice</h2>
<ol>
<li><a href="https://claude.ai/chat/6fde3a95-1297-4a13-89c8-1a8f372b600e#1-descripci%C3%B3n-general">Descripción general</a></li>
<li><a href="https://claude.ai/chat/6fde3a95-1297-4a13-89c8-1a8f372b600e#2-arquitectura">Arquitectura</a></li>
<li><a href="https://claude.ai/chat/6fde3a95-1297-4a13-89c8-1a8f372b600e#3-estructura-del-repositorio">Estructura del repositorio</a></li>
<li><a href="https://claude.ai/chat/6fde3a95-1297-4a13-89c8-1a8f372b600e#4-hardware">Hardware</a></li>
<li><a href="https://claude.ai/chat/6fde3a95-1297-4a13-89c8-1a8f372b600e#5-instalaci%C3%B3n-paso-a-paso">Instalación paso a paso</a></li>
<li><a href="https://claude.ai/chat/6fde3a95-1297-4a13-89c8-1a8f372b600e#6-configuraci%C3%B3n-env">Configuración <code>.env</code></a></li>
<li><a href="https://claude.ai/chat/6fde3a95-1297-4a13-89c8-1a8f372b600e#7-servicios-systemd">Servicios systemd</a></li>
<li><a href="https://claude.ai/chat/6fde3a95-1297-4a13-89c8-1a8f372b600e#8-base-de-datos">Base de datos</a></li>
<li><a href="https://claude.ai/chat/6fde3a95-1297-4a13-89c8-1a8f372b600e#9-l%C3%B3gica-del-lector">Lógica del lector</a></li>
<li><a href="https://claude.ai/chat/6fde3a95-1297-4a13-89c8-1a8f372b600e#10-modo-admin-scan">Modo admin-scan</a></li>
<li><a href="https://claude.ai/chat/6fde3a95-1297-4a13-89c8-1a8f372b600e#11-api--referencia-completa">API — Referencia completa</a></li>
<li><a href="https://claude.ai/chat/6fde3a95-1297-4a13-89c8-1a8f372b600e#12-seguridad">Seguridad</a></li>
<li><a href="https://claude.ai/chat/6fde3a95-1297-4a13-89c8-1a8f372b600e#13-pruebas">Pruebas</a></li>
<li><a href="https://claude.ai/chat/6fde3a95-1297-4a13-89c8-1a8f372b600e#14-mantenimiento-y-operaci%C3%B3n">Mantenimiento y operación</a></li>
<li><a href="https://claude.ai/chat/6fde3a95-1297-4a13-89c8-1a8f372b600e#15-troubleshooting">Troubleshooting</a></li>
<li><a href="https://claude.ai/chat/6fde3a95-1297-4a13-89c8-1a8f372b600e#16-glosario">Glosario</a></li>
<li><a href="https://claude.ai/chat/6fde3a95-1297-4a13-89c8-1a8f372b600e#17-cr%C3%A9ditos-y-stack">Créditos y stack</a></li>
</ol>
<hr>
<h2>1. Descripción general</h2>
<p>Sistema completo de control de asistencia mediante tarjetas RFID, ejecutado
sobre <strong>Raspberry Pi 4 + lector RC522 (SPI)</strong>. Automatiza el registro de
entradas sin intervención manual: el estudiante acerca su tarjeta, el sistema
la identifica, valida el acceso y persiste el evento en SQLite.</p>
<p>El sistema se compone de <strong>tres servicios Flask independientes</strong> más dos
procesos de apoyo, todos gestionados por systemd.</p>

Servicio | Puerto | Descripción
-- | -- | --
rfid-reader | — | Lee tarjetas vía SPI, aplica lógica de acceso, escribe en la DB
rfid-crud | 5001 | Panel administrativo — CRUD completo, API REST, gestión de hardware
rfid-dashboard | 5000 | Dashboard de visualización en tiempo real (solo lectura)
network-watchdog | — | Reconecta Wi-Fi automáticamente ante caídas
rfid-incremental-vacuum | — | Timer diario a las 03:30 h — PRAGMA incremental_vacuum


<h3>Referencias</h3>
<ul>
<li>SQLite WAL: <a href="https://www.sqlite.org/wal.html">https://www.sqlite.org/wal.html</a></li>
<li>Flask: <a href="https://flask.palletsprojects.com/">https://flask.palletsprojects.com/</a></li>
<li>Gunicorn: <a href="https://gunicorn.org/">https://gunicorn.org/</a></li>
<li>systemd: <a href="https://www.freedesktop.org/software/systemd/man/systemd.service.html">https://www.freedesktop.org/software/systemd/man/systemd.service.html</a></li>
<li>NXP MFRC522 datasheet: <a href="https://www.nxp.com/docs/en/data-sheet/MFRC522.pdf">https://www.nxp.com/docs/en/data-sheet/MFRC522.pdf</a></li>
</ul>
<hr>
<p><em>Wiki generada a partir del código fuente del proyecto.
Actualizar este documento cada vez que cambie el comportamiento del sistema.</em></p></body></html><!--EndFragment-->
</body>
</html># Wiki — Sistema de Control de Asistencia RFID

> **ITSOEH · Ingeniería en Tecnologías de la Información y Comunicaciones**  
> Servicio Social 2026 · Adrián Moreno Méndez · Asesor: José Martín Oropeza Méndez

---

## Índice

1. [[Descripción general](https://claude.ai/chat/6fde3a95-1297-4a13-89c8-1a8f372b600e#1-descripci%C3%B3n-general)](#1-descripción-general)
2. [[Arquitectura](https://claude.ai/chat/6fde3a95-1297-4a13-89c8-1a8f372b600e#2-arquitectura)](#2-arquitectura)
3. [[Estructura del repositorio](https://claude.ai/chat/6fde3a95-1297-4a13-89c8-1a8f372b600e#3-estructura-del-repositorio)](#3-estructura-del-repositorio)
4. [[Hardware](https://claude.ai/chat/6fde3a95-1297-4a13-89c8-1a8f372b600e#4-hardware)](#4-hardware)
5. [[Instalación paso a paso](https://claude.ai/chat/6fde3a95-1297-4a13-89c8-1a8f372b600e#5-instalaci%C3%B3n-paso-a-paso)](#5-instalación-paso-a-paso)
6. [Configuración `.env`](#6-configuración-env)
7. [[Servicios systemd](https://claude.ai/chat/6fde3a95-1297-4a13-89c8-1a8f372b600e#7-servicios-systemd)](#7-servicios-systemd)
8. [[Base de datos](https://claude.ai/chat/6fde3a95-1297-4a13-89c8-1a8f372b600e#8-base-de-datos)](#8-base-de-datos)
9. [[Lógica del lector](https://claude.ai/chat/6fde3a95-1297-4a13-89c8-1a8f372b600e#9-l%C3%B3gica-del-lector)](#9-lógica-del-lector)
10. [[Modo admin-scan](https://claude.ai/chat/6fde3a95-1297-4a13-89c8-1a8f372b600e#10-modo-admin-scan)](#10-modo-admin-scan)
11. [[API — Referencia completa](https://claude.ai/chat/6fde3a95-1297-4a13-89c8-1a8f372b600e#11-api--referencia-completa)](#11-api--referencia-completa)
12. [[Seguridad](https://claude.ai/chat/6fde3a95-1297-4a13-89c8-1a8f372b600e#12-seguridad)](#12-seguridad)
13. [[Pruebas](https://claude.ai/chat/6fde3a95-1297-4a13-89c8-1a8f372b600e#13-pruebas)](#13-pruebas)
14. [[Mantenimiento y operación](https://claude.ai/chat/6fde3a95-1297-4a13-89c8-1a8f372b600e#14-mantenimiento-y-operaci%C3%B3n)](#14-mantenimiento-y-operación)
15. [[Troubleshooting](https://claude.ai/chat/6fde3a95-1297-4a13-89c8-1a8f372b600e#15-troubleshooting)](#15-troubleshooting)
16. [[Glosario](https://claude.ai/chat/6fde3a95-1297-4a13-89c8-1a8f372b600e#16-glosario)](#16-glosario)
17. [[Créditos y stack](https://claude.ai/chat/6fde3a95-1297-4a13-89c8-1a8f372b600e#17-cr%C3%A9ditos-y-stack)](#17-créditos-y-stack)

---

## 1. Descripción general

Sistema completo de control de asistencia mediante tarjetas RFID, ejecutado
sobre **Raspberry Pi 4 + lector RC522 (SPI)**. Automatiza el registro de
entradas sin intervención manual: el estudiante acerca su tarjeta, el sistema
la identifica, valida el acceso y persiste el evento en SQLite.

El sistema se compone de **tres servicios Flask independientes** más dos
procesos de apoyo, todos gestionados por systemd.

| Servicio | Puerto | Descripción |
|---|---|---|
| `rfid-reader` | — | Lee tarjetas vía SPI, aplica lógica de acceso, escribe en la DB |
| `rfid-crud` | 5001 | Panel administrativo — CRUD completo, API REST, gestión de hardware |
| `rfid-dashboard` | 5000 | Dashboard de visualización en tiempo real (solo lectura) |
| `network-watchdog` | — | Reconecta Wi-Fi automáticamente ante caídas |
| `rfid-incremental-vacuum` | — | Timer diario a las 03:30 h — `PRAGMA incremental_vacuum` |

### Restricciones de acceso intencionales

- El panel CRUD (`:5001`) escucha en `0.0.0.0`: accesible desde cualquier
  equipo de la red local (con credenciales).
- El dashboard (`:5000`) escucha **solo en `127.0.0.1`**: visible únicamente
  desde la propia Pi (o vía proxy reverso).

---

## 2. Arquitectura

```
┌──────────────────────────────────────────────────────────────┐
│                        Raspberry Pi 4                        │
│                                                              │
│  ┌───────────────┐   ┌─────────────────┐  ┌──────────────┐  │
│  │  rfid-reader  │   │    rfid-crud    │  │rfid-dashboard│  │
│  │  (root/SPI)   │   │    :5001        │  │  :5000 (lo)  │  │
│  │  poll 150 ms  │   │  2w × 2t        │  │  2w × 2t     │  │
│  │  debounce 2s  │   │  timeout 120s   │  │  timeout 30s │  │
│  └──────┬────────┘   └────────┬────────┘  └──────┬───────┘  │
│         │                     │                   │          │
│         └─────────────────────┼───────────────────┘          │
│                               │                              │
│                       ┌───────▼────────┐                    │
│                       │   rfid.db      │                    │
│                       │  SQLite WAL    │                    │
│                       └───────────────┘                     │
│                                                              │
│  /run/rfid-shared/                                           │
│  ├── rfid_admin_mode       ← flag sesión admin-scan          │
│  ├── rfid_admin_uid        ← UID capturado (flock EX)        │
│  └── rfid_reader_status    ← "ok" / "error"                  │
│                                                              │
│  ┌──────────────────────┐  ┌──────────────────────────────┐  │
│  │   network-watchdog   │  │  rfid-incremental-vacuum     │  │
│  │   bash / loop 30 s   │  │  systemd timer — 03:30 h     │  │
│  └──────────────────────┘  └──────────────────────────────┘  │
└──────────────────────────────────────────────────────────────┘
          ▲
   [RC522 vía SPI]
          ▲
   [Tarjeta MIFARE]
```

### Flujo completo de una lectura

```
Tarjeta detectada (0–150 ms)
  │
  ├─► ¿Mismo UID hace < 2 s?  →  ignorar (debounce)
  │
  ├─► ¿rfid_admin_mode existe?
  │     Sí →  escribir en rfid_admin_uid (flock EX)
  │            NO registrar en DB
  │
  └─► consulta DB (3–11 ms típico)
        ├─ UID desconocido         → tipo_evento = 'rebote'
        ├─ tarjeta/alumno inactivo → tipo_evento = 'rebote'
        ├─ primera vez hoy         → tipo_evento = 'aceptado'
        └─ ya registrado hoy       → tipo_evento = 'ya_escaneado'

Dashboard (navegador) hace polling cada 800 ms → muestra el evento.
Tiempo total tarjeta→pantalla: ~250–350 ms típico / hasta ~1.1 s peor caso.
```

### Tiempos de respuesta

| Etapa | Típico | Peor caso |
|---|---|---|
| Detección RC522 | 0–75 ms | 150 ms |
| Consulta + escritura DB | 3–11 ms | 30–65 ms |
| Dashboard detecta el evento | 0–800 ms | 800 ms |
| **Total tarjeta → pantalla** | **~250–350 ms** | **~1.1 s** |

---

## 3. Estructura del repositorio

```
rfid-system/
├── crud/
│   ├── app_crud.py                  # Flask — panel admin (puerto 5001)
│   ├── rfid_software_admin.py       # ServiceManager + DatabaseManager
│   ├── static/fotos/                # Fotos JPEG de estudiantes (max 2 000 px)
│   └── templates/crud_dashboard.html
│
├── dashboard/
│   ├── app_dashboard.py             # Flask — dashboard (puerto 5000)
│   └── templates/dashboard.html
│
├── shared/
│   ├── rfid_reader.py               # Proceso de lectura RFID (root, SPI)
│   ├── init_db.py                   # Crea esquema SQLite desde cero
│   ├── run_incremental_vacuum.py    # VACUUM INCREMENTAL (ejecutado por timer)
│   ├── rfid.db                      # Base de datos (generada por init_db.py)
│   ├── backups/                     # Respaldos del panel admin
│   ├── reader.log
│   ├── network_watchdog.log
│   ├── network_watchdog.sh          # Watchdog de conectividad Wi-Fi
│   └── tests/
│       ├── conftest.py
│       ├── pytest.ini
│       ├── run_tests.sh
│       ├── test_smoke.py
│       ├── test_reader.py
│       ├── test_reader_extended.py
│       ├── test_crud_api.py
│       ├── test_dashboard_y_db.py
│       └── test_software_admin.py
│
├── scripts/
│   └── health_check.sh              # Verifica /api/health/db
│
├── logs/
│   ├── access.log
│   ├── error.log
│   └── health_check.log
│
├── rfid-incremental-vacuum.service
├── rfid-incremental-vacuum.timer
├── requirements.txt
├── requirements-ci.txt
└── README.md
```

---

## 4. Hardware

### 4.1 Componentes

| Componente | Especificación | Notas |
|---|---|---|
| Raspberry Pi | 4 Model B, 2 GB RAM o más | También funciona en 3B+ |
| Lector RFID | MFRC522 / RC522 (SPI, 3.3 V) | Velocidad SPI: 1 MHz |
| Tarjetas | MIFARE Classic 1K / 4K o Ultralight | Solo se lee el UID de fábrica |
| MicroSD | 16 GB mínimo, Clase 10 / A1 | Evitar tarjetas genéricas |
| Fuente | 5 V / 3 A USB-C oficial | Las genéricas causan undervoltage |

### 4.2 Pinout RC522 → Raspberry Pi 4

> **⚠️ El RC522 opera a 3.3 V.**  
> Conectarlo a 5 V daña el módulo y puede dañar la Pi.  
> El pin IRQ **no se conecta** — el reader usa polling, no interrupciones.

| RC522 | Función | Pin físico RPi4 | GPIO BCM |
|---|---|---|---|
| `3.3V` | Alimentación | 1 | — |
| `RST` | Reset | 22 | GPIO25 |
| `GND` | Tierra | 6 | — |
| `IRQ` | _No conectar_ | — | — |
| `MISO` | SPI MISO | 21 | GPIO9 |
| `MOSI` | SPI MOSI | 19 | GPIO10 |
| `SCK` | SPI CLK | 23 | GPIO11 |
| `SDA/SS` | SPI CE0 | 24 | GPIO8 |

### 4.3 Habilitar SPI

```bash
sudo raspi-config
# Interfacing Options → SPI → Enable → Finish
sudo reboot

# Verificar:
ls /dev/spidev*
# Esperado: /dev/spidev0.0
```

---

## 5. Instalación paso a paso

### Paso 1 — Clonar el repositorio

```bash
cd /home/admin
git clone <URL-del-repositorio> rfid-system
cd rfid-system
```

### Paso 2 — Entorno virtual y dependencias

```bash
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

### Paso 3 — Crear el archivo `.env`

```bash
nano /home/admin/rfid-system/.env
```

Contenido mínimo:

```ini
ADMIN_USER=admin
ADMIN_PASSWORD=cambia_esto_por_algo_seguro
```

Ver la [[sección 6](https://claude.ai/chat/6fde3a95-1297-4a13-89c8-1a8f372b600e#6-configuraci%C3%B3n-env)](#6-configuración-env) para todas las variables.

### Paso 4 — Inicializar la base de datos

```bash
python shared/init_db.py
# Salida esperada:
# ✅ Base de datos lista en: .../shared/rfid.db
# WAL mode activado — lecturas concurrentes sin bloqueo.
```

### Paso 5 — Directorio de archivos de señal IPC

```bash
sudo mkdir -p /run/rfid-shared
sudo chown admin:admin /run/rfid-shared
sudo chmod 750 /run/rfid-shared
```

> Este directorio vive en `/run/` (tmpfs) y desaparece al reiniciar.
> El reader lo recrea automáticamente al arrancar.

### Paso 6 — Instalar servicios systemd

```bash
# Copiar las unidades del vacuum (las demás: ver sección 7)
sudo cp rfid-incremental-vacuum.service /etc/systemd/system/
sudo cp rfid-incremental-vacuum.timer   /etc/systemd/system/

sudo systemctl daemon-reload
sudo systemctl enable --now \
    rfid-reader \
    rfid-crud \
    rfid-dashboard \
    rfid-incremental-vacuum.timer
```

### Paso 7 — Verificar el estado

```bash
sudo systemctl status rfid-reader rfid-crud rfid-dashboard

# Panel admin:   http://<IP-Pi>:5001
# Dashboard:     http://<IP-Pi>:5000  (desde la propia Pi)
```

---

## 6. Configuración `.env`

Todas las variables se inyectan a los servicios mediante `EnvironmentFile=`
en cada unidad systemd. Las marcadas ★ son **obligatorias**.

| Variable | Oblig. | Default | Descripción |
|---|---|---|---|
| `ADMIN_USER` | ★ | — | Usuario del panel admin |
| `ADMIN_PASSWORD` | ★ | — | Contraseña del panel admin |
| `ALLOWED_SUBNET` | — | `disabled` | CIDR(s) permitidos, ej. `192.168.1.0/24`. `disabled` = sin restricción |
| `ALLOW_HTTP_MIGRATIONS` | — | `false` | Activa `/api/migrate` (solo para migraciones puntuales) |
| `RFID_SSH_HOST` | — | `127.0.0.1` | Host para modo SSH remoto en `rfid_software_admin.py` |
| `RFID_SSH_USER` | — | `admin` | Usuario SSH |
| `RFID_SSH_PASSWORD` | — | — | Contraseña SSH (obligatoria si `RFID_USE_SSH` ≠ `never`) |
| `RFID_SSH_PORT` | — | `22` | Puerto SSH |
| `RFID_USE_SSH` | — | `auto` | `auto` / `always` / `never`. `auto` usa SSH si el host no es localhost |

---

## 7. Servicios systemd

### rfid-reader.service

```ini
[Unit]
Description=RFID Reader Service
After=network.target

[Service]
Type=simple
User=root
WorkingDirectory=/home/admin/rfid-system/shared
EnvironmentFile=/home/admin/rfid-system/.env
ExecStart=/home/admin/rfid-system/venv/bin/python \
    /home/admin/rfid-system/shared/rfid_reader.py
Restart=always
RestartSec=5

[Install]
WantedBy=multi-user.target
```

> Corre como `root` porque necesita acceso directo a `/dev/spidev*` y GPIO.

### rfid-crud.service

```ini
[Unit]
Description=RFID CRUD Service (Puerto 5001)
After=network.target rfid-reader.service

[Service]
Type=simple
User=admin
WorkingDirectory=/home/admin/rfid-system/crud
EnvironmentFile=/home/admin/rfid-system/.env
ExecStart=/home/admin/rfid-system/venv/bin/gunicorn \
    --workers 2 --threads 2 \
    --timeout 120 \
    --bind 0.0.0.0:5001 \
    app_crud:app
Restart=always
RestartSec=5

[Install]
WantedBy=multi-user.target
```

### rfid-dashboard.service

```ini
[Unit]
Description=RFID Dashboard Service (Puerto 5000)
After=network.target rfid-reader.service

[Service]
Type=simple
User=admin
WorkingDirectory=/home/admin/rfid-system/dashboard
EnvironmentFile=/home/admin/rfid-system/.env
ExecStart=/home/admin/rfid-system/venv/bin/gunicorn \
    --workers 2 --threads 2 \
    --timeout 30 \
    --bind 127.0.0.1:5000 \
    app_dashboard:app
Restart=always
RestartSec=5

[Install]
WantedBy=multi-user.target
```

> Escucha solo en `127.0.0.1`. Para exponerlo en la red, configurar nginx
> como proxy reverso con control de acceso.

### rfid-incremental-vacuum.service + .timer

```ini
# rfid-incremental-vacuum.service
[Unit]
Description=RFID DB — incremental vacuum
After=network.target

[Service]
Type=oneshot
User=admin
WorkingDirectory=/home/admin/rfid-system
ExecStart=/home/admin/rfid-system/venv/bin/python \
    /home/admin/rfid-system/shared/run_incremental_vacuum.py

# rfid-incremental-vacuum.timer
[Unit]
Description=Ejecuta rfid-incremental-vacuum.service diariamente a las 03:30

[Timer]
OnCalendar=*-*-* 03:30:00
Persistent=true
RandomizedDelaySec=300

[Install]
WantedBy=timers.target
```

### network-watchdog.service (crear manualmente)

```ini
[Unit]
Description=RFID Network Watchdog
After=network-online.target

[Service]
Type=simple
User=root
ExecStart=/bin/bash /home/admin/rfid-system/shared/network_watchdog.sh
Restart=always
RestartSec=10

[Install]
WantedBy=multi-user.target
```

Parámetros del script (`network_watchdog.sh`):

| Variable | Valor | Descripción |
|---|---|---|
| `CHECK_INTERVAL` | 30 s | Segundos entre chequeos |
| `FAIL_THRESHOLD` | 3 | Fallos consecutivos antes de reconectar |
| `PING_TARGETS` | 8.8.8.8, 1.1.1.1 | Destinos de ping |
| `PING_TIMEOUT` | 3 s | Timeout por intento |

### Comandos de gestión

```bash
# Estado general
sudo systemctl status rfid-reader rfid-crud rfid-dashboard

# Logs en tiempo real
sudo journalctl -u rfid-reader -f
sudo journalctl -u rfid-crud -f

# Timer vacuum
systemctl list-timers | grep rfid
sudo systemctl start rfid-incremental-vacuum.service   # forzar manualmente
```

---

## 8. Base de datos

### 8.1 Esquema completo (`init_db.py`)

```sql
PRAGMA journal_mode=WAL;
PRAGMA synchronous=NORMAL;
PRAGMA auto_vacuum=INCREMENTAL;
PRAGMA foreign_keys=ON;

CREATE TABLE estudiantes (
    id               INTEGER PRIMARY KEY AUTOINCREMENT,
    nombre           TEXT NOT NULL,
    apellido_paterno TEXT NOT NULL,
    apellido_materno TEXT,
    matricula        TEXT UNIQUE NOT NULL,
    carrera          TEXT DEFAULT 'ITIC''s',
    semestre         INTEGER,
    grupo            TEXT DEFAULT '',
    correo           TEXT,
    estado           TEXT DEFAULT 'activo'
                     CHECK(estado IN ('activo','inactivo')),
    foto             TEXT,
    created_at       DATETIME DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE tarjetas (
    id            INTEGER PRIMARY KEY AUTOINCREMENT,
    uid           TEXT UNIQUE NOT NULL,
    id_estudiante INTEGER REFERENCES estudiantes(id) ON DELETE SET NULL,
    activa        INTEGER DEFAULT 1 CHECK(activa IN (0,1)),
    asignada_en   DATETIME DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE registros_asistencia (
    id            INTEGER PRIMARY KEY AUTOINCREMENT,
    id_estudiante INTEGER REFERENCES estudiantes(id) ON DELETE SET NULL,
    uid           TEXT NOT NULL,
    timestamp     DATETIME DEFAULT CURRENT_TIMESTAMP,
    fecha_dia     TEXT NOT NULL,
    tipo_evento   TEXT NOT NULL
                  CHECK(tipo_evento IN
                    ('aceptado','rebote','ya_escaneado','desconocido','entrada')),
    mensaje       TEXT DEFAULT ''
);

CREATE TABLE audit_log (
    id        INTEGER PRIMARY KEY AUTOINCREMENT,
    timestamp TEXT NOT NULL,
    ip        TEXT,
    accion    TEXT NOT NULL,
    detalle   TEXT,
    resultado TEXT NOT NULL
);
```

### 8.2 Índices

```sql
-- Simples
CREATE INDEX idx_reg_fecha        ON registros_asistencia(fecha_dia);
CREATE INDEX idx_reg_uid          ON registros_asistencia(uid);
CREATE INDEX idx_reg_evento       ON registros_asistencia(tipo_evento);
CREATE INDEX idx_tarj_uid         ON tarjetas(uid);
CREATE INDEX idx_est_estado       ON estudiantes(estado);
CREATE INDEX idx_est_semestre     ON estudiantes(semestre);
CREATE INDEX idx_audit_log_ts     ON audit_log(timestamp);

-- Compuestos (consultas frecuentes del CRUD y dashboard)
CREATE INDEX idx_reg_fecha_evento ON registros_asistencia(fecha_dia, tipo_evento);
CREATE INDEX idx_reg_est_evento   ON registros_asistencia(id_estudiante, tipo_evento);
CREATE INDEX idx_tarj_est_activa  ON tarjetas(id_estudiante, activa);
```

### 8.3 Tipos de evento

| `tipo_evento` | Significado | ¿Cuenta asistencia? |
|---|---|---|
| `aceptado` | Primera lectura válida del día | ✅ Sí |
| `entrada` | Alias legacy de `aceptado` | ✅ Sí |
| `ya_escaneado` | Tarjeta válida, pero ya registrada hoy | No (sin duplicar) |
| `rebote` | UID desconocido, tarjeta o alumno inactivo | ❌ No |
| `desconocido` | Alias legacy de `rebote` | ❌ No |

### 8.4 Comportamiento al eliminar un estudiante

Al eliminar un estudiante, sus tarjetas pasan a `id_estudiante = NULL`
(`ON DELETE SET NULL`) y sus registros de asistencia quedan huérfanos
**sin borrarse**. Esto es intencional: preserva la evidencia histórica
y permite reconciliar borrados accidentales.

Se recomienda **dar de baja** (marcar como `inactivo`) en lugar de
eliminar físicamente, salvo duplicados de captura.

### 8.5 Crecimiento estimado

| Alumnos activos | Escaneos/día | Crecimiento/día | Por semestre | Por año |
|---|---|---|---|---|
| 300 | 2–4 | ~150 KB | ~13 MB | ~30 MB |
| 500 | 2–4 | ~300 KB | ~27 MB | ~60 MB |

---

## 9. Lógica del lector

### 9.1 Constantes clave (`rfid_reader.py`)

| Constante | Valor | Descripción |
|---|---|---|
| `DEBOUNCE_S` | 2 s | Tiempo mínimo entre lecturas del mismo UID |
| `POLL_S` | 0.15 s | Intervalo de polling del lector |
| `SPI_SPEED` | 1 000 000 Hz | Velocidad del bus SPI |

### 9.2 Archivos de señal IPC

| Archivo | Escritor | Lector | Propósito |
|---|---|---|---|
| `/run/rfid-shared/rfid_admin_mode` | rfid-crud | rfid-reader | Flag de sesión admin-scan activa |
| `/run/rfid-shared/rfid_admin_uid` | rfid-reader | rfid-crud | UID capturado en modo admin (flock EX) |
| `/run/rfid-shared/rfid_reader_status` | rfid-reader | rfid-crud / dashboard | `ok` o `error` |

### 9.3 Modo sin hardware (entorno de desarrollo / CI)

Si `mfrc522` o `RPi.GPIO` no están disponibles, el reader imprime un
`WARNING` y entra en un `while True: time.sleep(60)`. No simula lecturas;
solo evita el crash. Los tests usan mocks para cubrir la lógica sin hardware.

### 9.4 Limpieza al salir

La función `cleanup()` (señales `SIGTERM` / `SIGINT`) elimina los tres
archivos de señal en `/run/rfid-shared/` y ejecuta `GPIO.cleanup()`,
dejando el sistema en estado limpio.

---

## 10. Modo admin-scan

El modo admin-scan captura UIDs de tarjetas físicas **sin registrar
asistencia**. Es útil al inicio de semestre para dar de alta muchas tarjetas
en una sola sesión.

### Flujo de señales

```
rfid-crud                          rfid-reader
    │                                  │
    │── POST /api/rfid/admin-scan/start ──▶ crea rfid_admin_mode
    │                                  │
    │                        [tarjeta detectada]
    │                                  │
    │                         ¿rfid_admin_mode existe?
    │                                  │ Sí
    │                                  ├── escribe rfid_admin_uid (flock EX)
    │                                  └── NO inserta en registros_asistencia
    │                                  │
    │── GET /api/rfid/admin-scan/status ──▶ lee rfid_admin_uid (flock EX)
    │◀── {uids: [...]} ─────────────────── elimina rfid_admin_uid
    │                                  │
    │── POST /api/rfid/admin-scan/stop ──▶ elimina rfid_admin_mode
    │                                       elimina rfid_admin_uid
```

> **Concurrencia:** `rfid_admin_uid` se accede con `fcntl.LOCK_EX` tanto
> en el reader (escritura) como en el CRUD (lectura/eliminación), evitando
> lecturas parciales de UIDs.

### Endpoints relacionados

| Método | Ruta | Descripción |
|---|---|---|
| POST | `/api/rfid/admin-scan/start` | Inicia sesión. Body: `{timeout: 300}` |
| GET | `/api/rfid/admin-scan/status` | Lista de UIDs capturados hasta ahora |
| POST | `/api/rfid/admin-scan/stop` | Cierra sesión y elimina archivos de señal |
| POST | `/api/rfid/admin-scan/guardar` | Inserta UIDs en `tarjetas`. Body: `{uids: [...]}` |
| POST | `/api/rfid/admin-scan/eliminar` | Elimina UIDs. Body: `{uids: [...], forzar: false}` |

---

## 11. API — Referencia completa

**Base URL del panel admin:** `http://<IP-Pi>:5001`  
**Auth:** HTTP Basic Auth en **todas** las rutas.  
**Formato de respuesta:** `{"success": true|false, ...}` salvo exportaciones.  
**Rate limiting:** 60 req/min por IP no autenticada · 5 fallos auth/min · 20/15 min.

---

### 11.1 Estadísticas y analítica

| Método | Ruta | Descripción |
|---|---|---|
| GET | `/api/estadisticas` | Contadores del día: estudiantes, tarjetas activas, aceptados hoy, total registros |
| GET | `/api/analytics` | Asistencia 7 días · por semestre · por hora (0–23 h) · top 10 alumnos |
| GET | `/api/asistencia/hoy` | Lista de IDs de estudiantes presentes hoy |

---

### 11.2 Estudiantes

| Método | Ruta | Descripción |
|---|---|---|
| GET | `/api/estudiantes` | Lista. Query: `semestre`, `grupo`, `buscar` |
| POST | `/api/estudiantes` | Crear estudiante |
| GET | `/api/estudiantes/grupos` | Agrupados por semestre/grupo con conteo de tarjetas |
| GET | `/api/estudiantes/<id>` | Obtener por ID |
| PUT | `/api/estudiantes/<id>` | Actualizar (foto anterior se borra del disco si cambia) |
| DELETE | `/api/estudiantes/<id>` | Eliminar (foto se borra; registros quedan huérfanos) |
| GET | `/api/estudiantes/<id>/perfil` | Perfil completo: datos + tarjetas + últimos 90 registros + total asistencias |
| POST | `/api/estudiantes/promover` | Sube semestre en +1. Body: `{ids?, desde_semestre?, grupo?, confirmar}` |
| POST | `/api/estudiantes/baja-masiva` | Marca como inactivos en bloque. Requiere `X-Requested-With: XMLHttpRequest` |
| POST | `/api/estudiantes/alta-masiva` | Importación masiva. Body: `{estudiantes: [{nombre, apellido_paterno, matricula, ...}]}` |

---

### 11.3 Tarjetas

| Método | Ruta | Descripción |
|---|---|---|
| GET | `/api/tarjetas` | Lista paginada. Query: `limit` (máx 200), `offset` |
| POST | `/api/tarjetas` | Crear tarjeta. Body: `{uid, id_estudiante?, activa}` |
| PUT | `/api/tarjetas/<id>` | Actualizar UID, asignación o estado activo |
| DELETE | `/api/tarjetas/<id>` | Eliminar tarjeta |
| POST | `/api/tarjetas/bulk-toggle` | Activar/desactivar por lista. Body: `{ids: [...], activa: 0|1}` |
| GET | `/api/rfid/desconocidos` | UIDs con rebotes sin tarjeta registrada (top 50) |
| GET | `/api/rfid/tarjetas-sin-asignar` | Tarjetas sin estudiante asignado (top 100) |
| GET | `/api/rfid/alumnos-sin-tarjeta` | Alumnos activos ITIC's sin ninguna tarjeta |
| GET | `/api/rfid/historial/<uid>` | Últimos 100 registros de un UID |
| GET | `/api/rfid/ultimo-scan` | Último evento registrado en la DB |

---

### 11.4 Captura de UID individual (modo escucha)

| Método | Ruta | Descripción |
|---|---|---|
| POST | `/api/rfid/listen/start` | Activa modo escucha para 1 UID. Body: `{timeout: 30}` |
| GET | `/api/rfid/listen/status` | Estado y UID capturado (si ya llegó) |
| POST | `/api/rfid/listen/stop` | Cancelar modo escucha |

---

### 11.5 Registros y auditoría

| Método | Ruta | Descripción |
|---|---|---|
| GET | `/api/registros` | Lista paginada. Query: `fecha`, `estado`, `uid`, `limit`, `offset` |
| GET | `/api/audit-log` | Bitácora de auditoría. Query: `accion`, `ip` |

---

### 11.6 Hardware y sistema

| Método | Ruta | Descripción |
|---|---|---|
| GET | `/api/hardware/status` | CPU temp · RAM % · disco % · uptime · estado RFID y DB |
| GET | `/api/hardware/services` | Estado (active/enabled) de los 3 servicios RFID |
| POST | `/api/hardware/services/<svc>/<action>` | `start` / `stop` / `restart` / `enable` / `disable` / `status` |
| GET | `/api/hardware/services/<svc>/logs` | Últimas N líneas de journalctl. Query: `lines` (máx 500) |
| GET | `/api/hardware/network/status` | IP · gateway · DNS · redes Wi-Fi disponibles |
| POST | `/api/hardware/network/scan` | Rescan de redes Wi-Fi |
| POST | `/api/hardware/network/connect` | Conectar a red. Body: `{ssid, password?}` |
| POST | `/api/hardware/network/disconnect` | Desconectar la interfaz Wi-Fi activa |
| POST | `/api/hardware/network/restart` | Reiniciar NetworkManager |
| POST | `/api/hardware/system/reboot` | Reiniciar la Pi. Requiere `X-Requested-With` + `{confirm: true}` |
| POST | `/api/hardware/system/shutdown` | Apagar la Pi. Requiere `X-Requested-With` + `{confirm: true}` |
| POST | `/api/hardware/system/optimize` | sync + drop_caches. Requiere `X-Requested-With` + `{confirm: true}` |

---

### 11.7 Base de datos (desde el panel)

| Método | Ruta | Descripción |
|---|---|---|
| GET | `/api/software/database/status` | Tamaño MB · conteos por tabla · número de respaldos |
| GET | `/api/health/db` | `PRAGMA integrity_check` — 200 si ok, 500 si hay corrupción |
| POST | `/api/software/database/backup` | Crear respaldo (usa `sqlite3.backup` para consistencia) |
| GET | `/api/software/database/backups` | Listar respaldos con tamaño y fecha |
| POST | `/api/software/database/restore` | Restaurar. Crea safety backup antes. Requiere `X-Requested-With` + `{filename, confirm: true}` |
| DELETE | `/api/software/database/backups/<file>` | Eliminar respaldo. Query: `confirm=true` |
| POST | `/api/software/database/purge/preview` | Previsualizar cuántos registros se borrarían |
| POST | `/api/software/database/purge` | Purgar registros. Crea respaldo previo automático. Requiere `X-Requested-With` |

---

### 11.8 Exportación (streaming CSV)

| Método | Ruta | Descripción |
|---|---|---|
| GET | `/api/export/estudiantes` | Padrón completo ITIC's — UTF-8 con BOM |
| GET | `/api/export/registros?fecha=YYYY-MM-DD` | Asistencia de una fecha específica |

> Los campos que comienzan con `= + - @` reciben prefijo `'` automáticamente
> para prevenir inyección de fórmulas al abrir el CSV en Excel / LibreOffice.

---

## 12. Seguridad

### 12.1 Estado de controles

| Control | Estado | Detalle |
|---|---|---|
| HTTP Basic Auth en todas las rutas | ✅ Activo | `hmac.compare_digest` — resistente a timing attacks |
| Rate limiting global | ✅ Activo | 60 req/min por IP; exento para autenticados |
| Rate limiting de fallos de auth | ✅ Activo | 5/min · 20/15 min por IP (ventana fija) |
| Registro de bloqueos en `audit_log` | ✅ Activo | Cada bloqueo queda con IP y timestamp |
| Content Security Policy | ✅ Activo | Cabecera en todas las respuestas |
| `X-Frame-Options: DENY` | ✅ Activo | Previene clickjacking |
| `X-Content-Type-Options: nosniff` | ✅ Activo | Previene MIME sniffing |
| Prevención de SQL injection | ✅ Activo | 100% consultas parametrizadas |
| Validación de nombres de respaldo | ✅ Activo | Regex `rfid_backup_\d{8}_\d{6}\.db` (path traversal) |
| Neutralización de fórmulas CSV | ✅ Activo | Prefijo `'` en campos con `= + - @` |
| `X-Requested-With` en destructivos | ✅ Activo | reboot · shutdown · restore · baja-masiva · purge |
| Allowlist de subred institucional | ⚙️ Listo, inactivo | Activar con `ALLOWED_SUBNET=x.x.x.0/24` en `.env` |
| HTTPS / TLS | ❌ Pendiente | **Prioridad alta** — credenciales viajan en texto claro |

### 12.2 Content Security Policy actual

```
default-src 'self';
script-src  'self' 'unsafe-inline' https://cdnjs.cloudflare.com;
style-src   'self' 'unsafe-inline' https://fonts.googleapis.com;
font-src    'self' https://fonts.gstatic.com;
img-src     'self' data:;
connect-src 'self';
object-src  'none';
base-uri    'self';
form-action 'self';
frame-ancestors 'none'
```

### 12.3 Recomendaciones pendientes (priorizadas)

| Prioridad | Acción | Beneficio |
|---|---|---|
| 🔴 Alta | Instalar nginx con TLS delante del CRUD | Credenciales cifradas en tránsito |
| 🔴 Alta | Cambiar `ADMIN_PASSWORD` por ≥16 chars aleatorios | Resiste ataques de diccionario |
| 🟡 Media | Activar `ALLOWED_SUBNET` en `.env` | Solo la red institucional accede al panel |
| 🟢 Baja | Añadir `confirm` a `/api/hardware/network/restart` | Consistencia con otras operaciones destructivas |

---

## 13. Pruebas

### 13.1 Ejecutar la suite completa

```bash
cd /home/admin/rfid-system/shared

# Usando el script incluido:
bash tests/run_tests.sh

# O directamente con pytest:
source ../venv/bin/activate
pytest tests/ -v --tb=short

# Con reporte de cobertura:
pytest tests/ --cov=.. --cov-report=term-missing
```

### 13.2 Cobertura por archivo

| Archivo de prueba | Qué cubre |
|---|---|
| `test_smoke.py` | Importación y arranque básico de cada módulo |
| `test_reader.py` | Lógica de acceso: `aceptado`, `rebote`, `ya_escaneado`, tarjeta/alumno inactivo |
| `test_reader_extended.py` | Debounce, modo admin-scan, escritura/lectura de archivos de señal |
| `test_crud_api.py` | Endpoints REST: CRUD estudiantes/tarjetas/registros, exportación, hardware |
| `test_dashboard_y_db.py` | `/api/estado`, `/api/ultimo-evento`, normalización de foto |
| `test_software_admin.py` | `ServiceManager` (mocks de systemctl) y `DatabaseManager` (backup, restore, purge) |

### 13.3 Dependencias CI

```bash
pip install -r requirements-ci.txt
```

El hardware RC522 se excluye automáticamente: si `mfrc522` no está
instalado, `RFID_OK = False` y el reader entra en modo espera. Los
tests inyectan mocks de hardware para cubrir toda la lógica de acceso.

---

## 14. Mantenimiento y operación

### 14.1 Health check automático

```bash
# Agregar a crontab (crontab -e):
*/5 * * * * /bin/bash /home/admin/rfid-system/scripts/health_check.sh
```

El script llama a `/api/health/db` y registra cualquier fallo en
`logs/health_check.log`. Requiere que `.env` esté accesible con
`ADMIN_USER` y `ADMIN_PASSWORD`.

### 14.2 Respaldos automáticos (recomendado)

```bash
# crontab -e — respaldo cada 2 horas en horario escolar (lun–vie)
0 7-20/2 * * 1-5 curl -s \
  -u "$ADMIN_USER:$ADMIN_PASSWORD" \
  -X POST http://127.0.0.1:5001/api/software/database/backup \
  >> /home/admin/rfid-system/logs/backup_cron.log 2>&1
```

Los respaldos se guardan en `shared/backups/` con el nombre
`rfid_backup_YYYYMMDD_HHMMSS.db`.

### 14.3 Rotación de logs

```
# /etc/logrotate.d/rfid-system
/home/admin/rfid-system/shared/*.log
/home/admin/rfid-system/logs/*.log {
    weekly
    rotate 8
    compress
    missingok
    notifempty
}
```

### 14.4 Aplicar migraciones de esquema

```bash
# 1. Crear respaldo previo
curl -s -u admin:pass -X POST \
    http://127.0.0.1:5001/api/software/database/backup

# 2. Activar migraciones en .env
echo "ALLOW_HTTP_MIGRATIONS=true" >> /home/admin/rfid-system/.env
sudo systemctl restart rfid-crud

# 3. Aplicar migración
curl -s -u admin:pass -X POST \
    http://127.0.0.1:5001/api/migrate | python3 -m json.tool

# 4. Desactivar (obligatorio — no dejar activo en producción)
sed -i 's/ALLOW_HTTP_MIGRATIONS=true/ALLOW_HTTP_MIGRATIONS=false/' \
    /home/admin/rfid-system/.env
sudo systemctl restart rfid-crud
```

### 14.5 Purgar registros al cierre de semestre

```bash
# Previsualizar cuántos registros se borrarían
curl -s -u admin:pass \
  -X POST \
  -H "Content-Type: application/json" \
  -H "X-Requested-With: XMLHttpRequest" \
  -d '{"fecha_hasta":"2026-06-30","carrera":"ITIC'\''s"}' \
  http://127.0.0.1:5001/api/software/database/purge/preview

# Ejecutar (crea safety backup automáticamente antes de borrar)
curl -s -u admin:pass \
  -X POST \
  -H "Content-Type: application/json" \
  -H "X-Requested-With: XMLHttpRequest" \
  -d '{"fecha_hasta":"2026-06-30","carrera":"ITIC'\''s","confirm":true}' \
  http://127.0.0.1:5001/api/software/database/purge
```

### 14.6 Promover un grupo completo de semestre

```bash
# Preview (sin aplicar)
curl -s -u admin:pass \
  -X POST \
  -H "Content-Type: application/json" \
  -d '{"desde_semestre":3,"grupo":"A","confirmar":false}' \
  http://127.0.0.1:5001/api/estudiantes/promover

# Aplicar
curl -s -u admin:pass \
  -X POST \
  -H "Content-Type: application/json" \
  -d '{"desde_semestre":3,"grupo":"A","confirmar":true}' \
  http://127.0.0.1:5001/api/estudiantes/promover
```

---

## 15. Troubleshooting

| Síntoma | Causa probable | Solución |
|---|---|---|
| El reader no detecta tarjetas | SPI no habilitado o cable suelto | `ls /dev/spidev*`. Si no aparece, re-habilitar SPI en `raspi-config`. Revisar todos los cables Dupont. |
| `rfid-crud` no arranca | Faltan variables de entorno | Verificar que `.env` tiene `ADMIN_USER` y `ADMIN_PASSWORD`. `journalctl -u rfid-crud -n 50` |
| Error 401 en todas las rutas | Credenciales incorrectas | Comparar el valor en `.env` con el que se usa en la solicitud. |
| Error 429 al acceder | Demasiados intentos fallidos | Esperar 1 min (límite corto) o 15 min (límite largo). Ver `audit_log`. |
| Lectura duplicada en la misma pasada | `DEBOUNCE_S` insuficiente | Aumentar `DEBOUNCE_S` a 3–5 s en `rfid_reader.py` y reiniciar el servicio. |
| `audit_log` no existe (error SQL) | Migración no aplicada | Ejecutar `/api/migrate` (ver §14.4). |
| Wi-Fi se cae y no se recupera | Watchdog detenido | `sudo systemctl restart network-watchdog` |
| Fotos no aparecen en el dashboard | Ruta incorrecta en DB | El dashboard sirve fotos desde `crud/static/fotos/` vía `/fotos/<filename>`. Solo debe guardarse el nombre del archivo. |
| DB crece inesperadamente | Sin depuración periódica | Usar `/api/software/database/purge` al cierre de semestre. |
| Respaldo falla en silencio | Disco lleno o sin permisos | `df -h /home/admin`. Verificar que `admin` tiene escritura en `shared/backups/`. |
| El reader se reinicia constantemente | Error de hardware o permiso SPI | `sudo journalctl -u rfid-reader -f` para ver el error exacto. |
| La sesión admin-scan no captura UIDs | Archivos de señal sin permisos | `ls -la /run/rfid-shared/`. El reader (root) debe poder escribir ahí. |

---

## 16. Glosario

| Término | Definición |
|---|---|
| **UID** | Número único de fábrica de la tarjeta RFID (4 bytes). Se lee sin autenticar sectores. |
| **SPI** | Serial Peripheral Interface — bus sincrónico de comunicación entre la Pi y el RC522. |
| **WAL** | Write-Ahead Logging — modo SQLite que permite lecturas concurrentes sin bloquear escrituras. |
| **Debounce** | Ignorar lecturas repetidas del mismo UID dentro de `DEBOUNCE_S` segundos. |
| **Modo admin-scan** | Sesión de captura masiva de UIDs vía archivos de señal. No registra asistencia. |
| **IPC** | Inter-Process Communication — aquí implementado con archivos en `/run/rfid-shared/` y `flock`. |
| **flock** | Llamada de sistema POSIX para bloqueo de archivos — garantiza acceso exclusivo a `rfid_admin_uid`. |
| **CRUD** | Create / Read / Update / Delete — el panel administrativo completo. |
| **CSP** | Content Security Policy — cabecera HTTP que limita los recursos cargables por el navegador. |
| **Rate limiting** | Límite de peticiones por unidad de tiempo para prevenir abuso o fuerza bruta. |
| **HMAC** | Hash-based Message Authentication Code — comparación de credenciales resistente a timing attacks. |
| **Safety backup** | Respaldo automático creado por el sistema _antes_ de una operación destructiva (restore, purge). |
| **Purge** | Eliminación controlada de registros de asistencia antiguos, siempre con safety backup previo. |
| **audit_log** | Tabla que registra acciones administrativas sensibles: IP, acción, detalle, resultado. |
| **MIFARE** | Familia de tarjetas de NXP compatibles con ISO 14443A. Las más comunes son Classic 1K y Ultralight. |
| **oneshot** | Tipo de servicio systemd que ejecuta un proceso y termina (vs. `simple`, que corre indefinidamente). |
| **Gunicorn** | Servidor WSGI de producción que ejecuta la app Flask con múltiples workers y threads. |

---

## 17. Créditos y stack

### Equipo

| Rol | Nombre |
|---|---|
| Desarrollador | Adrián Moreno Méndez — Matrícula 22011747 |
| Asesor | José Martín Oropeza Méndez |
| Institución | ITSOEH — Ingeniería en Tecnologías de la Información y Comunicaciones |
| Modalidad | Servicio Social 2026 |

### Stack tecnológico

| Componente | Versión | Uso |
|---|---|---|
| Python | 3.13 | Lenguaje principal |
| Flask | 3.1.3 | Framework web (crud + dashboard) |
| Gunicorn | 26.0.0 | Servidor WSGI de producción |
| SQLite | (sistema) | Base de datos local (WAL + auto_vacuum) |
| Flask-Limiter | 4.1.1 | Rate limiting |
| Pillow | 12.3.0 | Validación y reescalado de fotos |
| mfrc522 | 0.0.7 | Driver Python del lector RC522 |
| RPi.GPIO | 0.7.1 | Control de GPIO para el reset del lector |
| pytest | (CI) | Suite de pruebas automatizadas |

### Referencias

- SQLite WAL: <https://www.sqlite.org/wal.html>
- Flask: <https://flask.palletsprojects.com/>
- Gunicorn: <https://gunicorn.org/>
- systemd: <https://www.freedesktop.org/software/systemd/man/systemd.service.html>
- NXP MFRC522 datasheet: <https://www.nxp.com/docs/en/data-sheet/MFRC522.pdf>

---

_Wiki generada a partir del código fuente del proyecto.
Actualizar este documento cada vez que cambie el comportamiento del sistema._