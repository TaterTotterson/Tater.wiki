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

### camera_event
Tool: camera_event  
Arguments:
- area
- camera

### doorbell_alert
Tool: doorbell_alert  
Optional arguments:
- camera
- players
- tts_entity
- notifications
- area

### events_query_brief
Tool: events_query_brief  
Arguments:
- area
- timeframe
- query

### weather_brief
Tool: weather_brief  
Arguments:
- hours
- query

---

You now have native, UI-driven Home Assistant automations powered by Tater.
