# Tater Automations for Home Assistant

`tater_automations` lets Home Assistant automations call **Tater automation-only plugins directly**, without using the conversation agent and without writing YAML.

Everything is done through a native Home Assistant **Automation Action**.

---

## 1) Enable the Automations Platform in Tater

Before installing the Home Assistant integration, make sure Tater’s Automations platform is running.

1. Open **Tater WebUI**
2. Go to **Platform Settings**
3. Enable **Automation Settings (ha_automations)**
4. Confirm the bind port (default: **8788**)
5. Start / apply settings

Tater will now accept automation tool calls at:

http://<tater_host>:8788/tater-ha/v1/tools/<tool_name>

---

## 2) Install `tater_automations` via HACS

### Add the repository

1. In Home Assistant, go to **HACS → Integrations**
2. Click **⋮ → Custom repositories**
3. Add:
   - Repository: https://github.com/TaterTotterson/tater_automations
   - Category: **Integration**
4. Click **Add**

### Install the integration

1. In **HACS → Integrations**, find **Tater Automations**
2. Click **Download**
3. Restart Home Assistant

---

## 3) Add the Tater Automations integration

1. Go to **Settings → Devices & services**
2. Click **Add integration**
3. Search for **Tater Automations**
4. Enter:
   - **Host**: IP or hostname of your Tater instance  
     Example: 10.4.20.173
   - **Port**: 8788

---

## 4) Using Tater Automations in the UI (No YAML)

After installation, Home Assistant exposes a native action you can use directly in the Automation editor.

### Add an action

1. Create or edit an automation
2. Under **Actions**, click **Add action**
3. Search for **Tater Automations**
4. Select **Call Tater automation tool**

---

### Action fields explained

**Tool**
- Must match the plugin name in Tater exactly

**Arguments**
- Key/value fields passed directly to the plugin

---

## 5) Automation Plugin Reference

Below are the automation-only tools exposed by Tater Automations.
Use the **Tool** name exactly as shown, and provide the listed arguments
using the Home Assistant Automation UI.

---

### 📷 camera_event

**Tool**
- camera_event

**Required arguments**
- area  
  Human-friendly area name (example: `front yard`)
- camera  
  Home Assistant camera entity (example: `camera.front_door_high`)

**Purpose**
- Captures a camera snapshot
- Uses vision AI to describe the scene
- Stores a durable event under the area for later queries

---

### 🔔 doorbell_alert

**Tool**
- doorbell_alert

**Optional arguments**
- camera  
  Camera entity to snapshot (defaults to plugin setting)
- players  
  List of `media_player` entities for TTS output
- tts_entity  
  TTS service entity (example: `tts.piper`)
- notifications  
  true / false — also post notifications and log events
- area  
  Area label used for event storage (example: `front door`)

**Purpose**
- Speaks a doorbell alert via TTS
- Optionally posts notifications
- Logs the event per-area for history and queries

---

### 📝 events_query_brief

**Tool**
- events_query_brief

**Arguments**
- area  
  Optional area to filter events (example: `front yard`)
- timeframe  
  One of:
  - `today`
  - `yesterday`
  - `last_24h`
  - Specific date (example: `2025-10-14`)
- query  
  Full natural-language request (example:  
  `What happened in the front yard today?`)

**Purpose**
- Returns a very short, plain-text summary
- Safe for automation variables and HA sensors
- Optimized for low character count

---

### 🌤️ weather_brief

**Tool**
- weather_brief

**Arguments**
- hours  
  Number of hours to summarize (default: 12)
- query  
  Natural-language context (example:  
  `What was the weather like overnight?`)

**Purpose**
- Summarizes recent weather from HA sensors
- Outputs a compact, automation-safe string
- Designed to stay under HA’s 255 character limit

---

You now have native, UI-driven Home Assistant automations powered by Tater.
