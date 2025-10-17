# 🧠 Tater Automations Event System Setup Guide

Bring true *memory* and awareness to your smart home with Tater’s new **Automations Event System** — introduced in **v35**.  
This guide walks you through setting up the **Automations Platform**, **Camera Event Plugin**, **Doorbell Alert Plugin**, and **Events Query Plugin** so your home can *see, describe, and remember* what happens around it.

---

## ⚙️ 1. Enable the Automations Platform

Tater’s Automations Platform runs a small API service (default **port 8788**) that connects your Home Assistant automations to Tater’s AI brain.

### ✅ Check that it’s enabled
In your WebUI:
1. Go to **Platform Settings → Automations Platform**
2. Ensure it’s toggled **ON**.
3. The log should show:
   ```
   [Automations] Listening on http://127.0.0.1:8788
   ```

### 🔌 Default Endpoints

| Endpoint | Description |
|-----------|-------------|
| `/tater-ha/v1/message` | Routes automation text to the AI (e.g., “run doorbell alert”). |
| `/tater-ha/v1/events/add` | Adds new structured events (camera, door, HVAC, etc.) to Redis. |
| `/tater-ha/v1/events/search` | Retrieves events for summaries and queries. |

> 💡 Tip: The **Event Retention** setting controls how long events are kept (2 days, 1 week, forever).

---

## 🔐 2. Create a Long-Lived Token in Home Assistant

Tater uses your HA API to stay time-synchronized and pull camera snapshots.

1. In Home Assistant, go to your **Profile** (bottom-left corner).  
2. Scroll to **Long-Lived Access Tokens** → **Create Token**.  
3. Copy the token.

Then, in Tater:
- Open **Plugin Settings → Events Query Plugin**
- Fill in:
  - `HA_BASE_URL`: your HA URL (e.g., http://homeassistant.local:8123)
  - `HA_TOKEN`: your new token
  - `TIME_SENSOR_ENTITY`: usually `sensor.date_time_iso`

---

## 🎥 3. Set Up Camera Event Automations in Home Assistant

The **Camera Event Plugin** listens for motion alerts and sends a snapshot for description and logging.

1. In Home Assistant, go to **Settings → Automations → Add Automation**.
2. Choose **Device Trigger** → your camera → “Motion detected”.
3. Add an **Action** → **Call Service** → `conversation.process`
4. Fill in:

```
text: run camera event in the back yard on camera.back_yard_high
agent_id: conversation.tater_automations
```

5. Give it a name, e.g. **Tater Protect Camera Event Backyard**.

### ⏲ Add a Cooldown (Recommended but Optional)

To prevent spam from cameras that trigger frequently, set up a cooldown timer.

---

#### ➕ Step 1: Create the Time Entity

1. In Home Assistant, go to **Settings → Devices & Services → Helpers**.  
2. Click **+ Create Helper** → choose **Date and/or Time** → select **Date and time**.  
3. Name it something like `Last Backyard Triggered`.  
4. This will create an entity called:
   ```
   input_datetime.last_back_yard_triggered
   ```

---

#### ⚙️ Step 2: Add the Cooldown Logic

Now edit your automation YAML and include the following **template condition** to skip triggers that occur too frequently:

```
{% set last = states('input_datetime.last_back_yard_triggered') %}
{% if last != 'unknown' %}
  {{ (as_timestamp(now()) - as_timestamp(last)) > 300 }}
{% else %}
  true
{% endif %}
```

This ensures the automation only runs if at least **5 minutes (300 seconds)** have passed since the last trigger.

---

#### 🧩 Step 3: Example Full Automation YAML

Below is a complete example you can paste directly into Home Assistant’s **Automation YAML editor** (found under “⋮ → Edit in YAML”):

```
alias: Tater Protect Camera Event Backyard
description: ""
triggers:
  - type: turned_on
    device_id: 8b150188a8e4190283e6a1409c99f99d
    entity_id: d83cedc4bb08dbddbb0e9965db294266
    domain: binary_sensor
    trigger: device
  - type: turned_on
    device_id: 8b150188a8e4190283e6a1409c99f99d
    entity_id: c95c47bb9c0dc4b5bd7f5daa128f7163
    domain: binary_sensor
    trigger: device
conditions:
  - condition: template
    value_template: >
      {% set last = states('input_datetime.last_back_yard_triggered') %}
      {% if last != 'unknown' %}
        {{ (as_timestamp(now()) - as_timestamp(last)) > 300 }}
      {% else %}
        true
      {% endif %}
actions:
  - action: conversation.process
    metadata: {}
    data:
      text: run camera event in the back yard on camera.back_yard_high
      agent_id: conversation.tater_automations
  - action: input_datetime.set_datetime
    target:
      entity_id: input_datetime.last_back_yard_triggered
    data:
      datetime: "{{ now().isoformat() }}"
mode: single
```

---

#### 💡 Notes
- The **cooldown helper** prevents spamming the AI endpoint when cameras detect continuous motion.  
- The **Camera Event Plugin** also includes its *own internal cooldown*, but this HA-level timer ensures better system efficiency.  
- You can reuse this same pattern for **front yard**, **garage**, or **porch** cameras by creating separate input_datetime helpers (e.g., `input_datetime.last_front_yard_triggered`).  

---

Tater’s **Camera Event Plugin** already has its *own internal cooldown*,  
but this HA-side cooldown is **strongly recommended** so your AI-powered endpoint isn’t flooded with repeated events when cameras are noisy or overly sensitive.

---

## 🚪 4. Update Doorbell Automation (Optional)

If you already have a **Doorbell Alert Automation**, update its action text to match:

```
text: run doorbell alert on camera.front_door_high
agent_id: conversation.tater_automations
```

This ensures the plugin logs every visitor into the event system for later recall.

---

## 🧩 5. Verify Event Logging

After motion or doorbell activity:
1. Open **Redis** (or use the built-in key browser).
2. You’ll see keys like:
   ```
   tater:automations:events:camera_event
   tater:automations:events:doorbell_alert
   ```
3. Each entry includes structured JSON with:
   - `area` — front yard, back yard, garage, etc.
   - `message` — AI-generated description.
   - `ha_time` — timestamp synced from Home Assistant.
   - `source` — which plugin created it.

---

## 🧠 6. Query Events Naturally

Now that events are stored, you can use the **Events Query Plugin** in Tater WebUI or Home Assistant.

### Example prompts:
- “What happened in the front yard today?”
- “Was anyone in the backyard yesterday?”
- “How long were the dogs outside?”
- “Who came to the door this morning?”

Tater will summarize everything using the event logs — grouping related moments and reasoning over duration, time, and area.

---

## 🔍 7. Troubleshooting Tips

| Issue | Fix |
|-------|-----|
| Nothing returned from query | Check Redis for `tater:automations:events:*` keys. |
| Wrong timestamps | Ensure `sensor.date_time_iso` exists and is configured. |
| Duplicate triggers | Verify HA cooldown or adjust plugin cooldown. |
| Timeout errors | Check that port 8788 is open and accessible locally. |

---

## 🧩 8. Plugin Overview

| Plugin Name | Description | Platform |
|--------------|-------------|-----------|
| `camera_event` | Detects motion, describes activity, and logs structured events. | automations |
| `doorbell_alert` | Describes visitors, announces via TTS, and logs to events. | automations |
| `events_query` | Summarizes all stored events by time, area, or activity. | webui, homeassistant |

---

## 🧭 Example Flow

1. **Camera motion detected** → Home Assistant automation triggers.  
2. HA calls → `conversation.process` → sends text “run camera event in the back yard...”  
3. Tater’s **Automations Platform** (port 8788) receives it and calls the **Camera Event Plugin**.  
4. The plugin captures a snapshot, describes it with Vision AI, and posts to `/events/add`.  
5. Later, the **Events Query Plugin** can summarize everything — across hours, areas, or days.

---

### 🥔 In short:
You’ve just given Tater **eyes, memory, and context** — your home can now *see what happened, when, and where*.