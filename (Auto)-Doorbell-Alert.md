# Doorbell Alert Automation (doorbell_alert)

The **Doorbell Alert** plugin is an automation-only Tater plugin designed to handle doorbell or front-door camera triggers in Home Assistant.

When triggered, it:
- Captures a snapshot from the configured camera
- Uses a Vision model to briefly describe what’s at the door
- Speaks the alert over one or more media players using TTS
- Optionally stores a durable event for later queries
- Optionally posts a Home Assistant notification

This plugin is designed to run **without any arguments**, using defaults configured in the Tater WebUI.

---

## What This Plugin Is For

Use `doorbell_alert` when you want:

- A spoken announcement like “Someone is at the door…”
- Automatic doorbell announcements across your house
- Door events stored for later queries (“Did anyone come by today?”)
- Zero YAML or JSON editing in Home Assistant

This plugin is **automation-first**, not conversational.

---

## Requirements

Before using this plugin, make sure you have:

- Tater running with the **Automations platform enabled**
- The **Doorbell Alert** plugin enabled in Tater
- A Home Assistant camera entity for your doorbell or front door
- At least one media_player entity for TTS playback
- A Vision-capable LLM endpoint for snapshot descriptions

---

## Plugin Configuration (Tater WebUI)

All required configuration is done **once** in the Tater WebUI.

### Required Settings

- **Home Assistant Base URL**
- **Home Assistant Long-Lived Token**
- **Camera Entity**
  - Example: `camera.doorbell_high`
- **Media Players**
  - One per line
  - Example:
    ```
    media_player.living_room
    media_player.kitchen
    ```
- **TTS Entity**
  - Example: `tts.piper`
- **Area Label**
  - Example: `front door`

### Optional Settings

- **Enable Notifications**
  - If enabled, posts HA notifications and stores events
- **Vision Model / API**
  - Used to generate a short spoken description

Once these are set, **no arguments are required** when calling the plugin.

---

## Creating the Home Assistant Automation

### Step 1: Create a New Automation

In Home Assistant:
1. Go to **Settings → Automations**
2. Click **Create Automation**
3. Choose **Start with an empty automation**

---

### Step 2: Add Triggers

Add one or more triggers, such as:
- Doorbell button pressed
- Motion detected on a door camera
- Binary sensor from a doorbell integration

Multiple triggers act as **OR** conditions — any one will fire the automation.

---

### Step 3: Add the Action

1. Click **Add Action**
2. Select **Tater Automations**
3. Choose **Call Tater automation tool**

Fill it in like this:

- **Tool:**  
  ```
  doorbell_alert
  ```

- **Arguments:**  
  *(leave empty)*

That’s it.

No YAML. No JSON. No REST calls.
<img width="1445" height="985" alt="Screenshot 2025-12-28 at 5 26 08 PM" src="https://github.com/user-attachments/assets/abf65312-e36a-44c1-a7cf-f16a6166e763" />


---

## Optional Overrides (Advanced)

Most users will never need this.

If you want to override defaults **for a specific automation**, you can supply arguments:

Example:
```yaml
camera: camera.front_porch_high
area: front porch
notifications: true
```

If no arguments are provided, the plugin always falls back to the WebUI settings.

---

## What Happens When It Runs

When triggered:

1. Tater fetches the latest snapshot from the camera
2. The Vision model generates a short description
3. TTS announces the alert on configured speakers
4. (Optional) A Home Assistant notification is sent
5. (Optional) A durable event is stored under:
   ```
   tater:automations:events:<area_slug>
   ```

Example stored area key:
```
tater:automations:events:front_door
```

---

## Example Use Cases

- Doorbell announcements throughout the house
- Nighttime alerts for unexpected visitors
- Logging front door activity for daily summaries
- Pairing with `events_query_brief` for dashboards

---

## Design Notes

- This plugin is **deterministic** and automation-safe
- AI is only used for vision description, not routing
- All defaults live in one place (Tater WebUI)
- Home Assistant stays clean and simple

This is the recommended pattern for all Tater automation plugins going forward.

---

## Summary

The **Doorbell Alert** plugin provides a clean, reliable, automation-first doorbell experience:

- One-click setup in Home Assistant
- Zero arguments required
- Smart defaults
- Optional AI-enhanced descriptions
- No GPU abuse from automation routing

🥔 Tater approves.
