# Clima Automatizado con n8n

Automatización del monitoreo climático para **Bucaramanga, Colombia**, utilizando n8n. Cada hora obtiene datos meteorológicos en tiempo real, genera un mensaje amigable con IA y los distribuye a Telegram, PostgreSQL y Google Sheets.

---

## Flujos de trabajo

El proyecto está compuesto por dos workflows:

### 1. `clima_automatizado` — Flujo principal

```
Schedule Trigger (cada hora)
    └── HTTP Request (Open-Meteo API)
            └── Code in JavaScript (procesar datos)
                    ├── Call 'tool_sheets' ──► Google Sheets
                    └── AI Agent (Groq llama-3.1-8b-instant)
                                └── Insert rows in a table (PostgreSQL)
                                            └── Send a text message (Telegram)
```

**Nodos:**

| Nodo | Tipo | Descripción |
|------|------|-------------|
| Schedule Trigger | Disparador | Ejecuta el flujo cada hora |
| HTTP Request | Integración | Consulta la API de Open-Meteo con las coordenadas de Bucaramanga (lat: 7.125, lon: -73.1198) |
| Code in JavaScript | Lógica | Extrae temperatura, velocidad del viento y código del clima; formatea fecha/hora en zona horaria `America/Bogota` |
| AI Agent | IA | Genera un mensaje corto y amigable adaptado a la hora del día usando Groq |
| Groq Chat Model | Modelo LLM | Modelo `llama-3.1-8b-instant` como cerebro del agente |
| Insert rows in a table | Base de datos | Guarda los datos en la tabla `clima` de PostgreSQL |
| Send a text message | Notificación | Envía el mensaje generado por la IA al chat de Telegram |
| Call 'tool_sheets' | Sub-workflow | Llama al workflow secundario para registrar datos en Google Sheets |

---

### 2. `tool_sheets` — Sub-workflow de Google Sheets

```
When Executed by Another Workflow
    └── actualizar_documento_sheet (Google Sheets — append)
```

Recibe los datos del flujo principal y los agrega como nueva fila en la hoja de cálculo de Google Sheets.

**Campos registrados:**
- `fecha`
- `temperature_c`
- `windspeed_kmh`
- `weather_code`

---

## Datos recopilados

Cada ejecución almacena:

| Campo | Descripción |
|-------|-------------|
| `fecha` | Timestamp ISO de la ejecución |
| `hora` | Hora local en formato `HH:MM:SS` (Bogotá) |
| `temperatura` | Temperatura en °C |
| `viento` | Velocidad del viento en km/h |
| `weather_code` | Código WMO del estado del clima |
| `mensaje` | Mensaje generado por la IA |

---

## Tecnologías utilizadas

- **[n8n](https://n8n.io/)** — Plataforma de automatización
- **[Open-Meteo API](https://open-meteo.com/)** — API gratuita de datos meteorológicos
- **[Groq](https://groq.com/)** — Inferencia LLM con modelo `llama-3.1-8b-instant`
- **PostgreSQL + [Neon](https://neon.tech/)** — Base de datos serverless en la nube para persistencia de registros
- **Google Sheets** — Hoja de cálculo para visualización de datos
- **Telegram Bot** — Canal de notificación en tiempo real
- **[ngrok](https://ngrok.com/)** — Túnel seguro usado durante el desarrollo para exponer n8n a internet

---

## Base de datos — PostgreSQL con Neon

[Neon](https://neon.tech/) es un servicio de PostgreSQL serverless en la nube. Se utilizó para alojar la base de datos sin necesidad de instalar ni mantener un servidor local.

La tabla principal usada es `clima` con los siguientes campos:

| Campo | Tipo | Descripción |
|-------|------|-------------|
| `id` | serial | Clave primaria autoincremental |
| `temperature_c` | numeric | Temperatura en °C |
| `windspeed_kmh` | numeric | Velocidad del viento en km/h |
| `weather_code` | integer | Código WMO del estado del clima |
| `mensaje` | text | Mensaje generado por la IA |
| `created_at` | timestamp | Fecha/hora de inserción |

---

## ngrok — Tunnel para pruebas locales

Cuando n8n se ejecuta en local, no tiene una URL pública accesible desde internet. Esto es un problema porque la **API de Telegram exige que el bot esté configurado con una URL HTTPS pública** para poder entregar actualizaciones y verificar la conexión.

**[ngrok](https://ngrok.com/)** resuelve esto creando un túnel seguro que expone el servidor local a internet con una URL pública temporal:

```
localhost:5678  ←──── ngrok ────►  https://xxxx.ngrok.io
                                          ↑
                               Telegram puede alcanzar esta URL
```

Durante el desarrollo, se configuró la URL generada por ngrok como la URL base de la instancia de n8n, permitiendo que Telegram se comunicara correctamente con el bot.

---

## Requisitos y credenciales

Para importar y ejecutar estos workflows se necesitan las siguientes credenciales configuradas en n8n:

| Credencial | Usado en |
|------------|----------|
| `Groq account` | AI Agent (modelo LLM) |
| `Postgres account` | Inserción en tabla `clima` (Neon) |
| `Google Sheets account` (OAuth2) | Sub-workflow `tool_sheets` |
| `Telegram API` (`n8n_bot`) | Envío de mensajes |

---

## Importar los workflows

1. En n8n, ir a **Workflows → Import from file**
2. Importar primero `tool_sheets.json`
3. Importar luego `clima_automatizado.json`
4. Configurar las credenciales requeridas
5. Activar el workflow `clima_automatizado`

> El workflow se ejecutará automáticamente cada hora una vez activado.
