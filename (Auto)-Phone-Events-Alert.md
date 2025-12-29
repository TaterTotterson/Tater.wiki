# 📱 Phone Events Alert

**Phone Events Alert** is an automation-only Tater plugin that sends a **real phone notification** when a camera is triggered.

Instead of just saying *“motion detected”*, Tater:
- Takes a **snapshot** from the camera
- Uses **vision AI** to describe what’s happening
- Sends a **clear, human-readable alert** to your phone
- Enforces a **cooldown**, so you don’t get spammed

This makes it perfect for:
- Doorbells
- Front door cameras
- Driveways
- Any “I actually want to know what’s happening” camera

---

## 🧠 What This Plugin Does

When triggered by a Home Assistant automation, it will:

1. Capture a snapshot from the specified camera  
2. Analyze the image with vision AI  
3. Generate a short description (person, delivery, vehicle, etc.)  
4. Send a push notification to your phone via the HA Companion App  
5. Respect a configurable cooldown (handled by Tater)

**No YAML templates. No sensors. No state hacks.**

---

## ✅ Requirements

Before using this plugin, you must already have:

- Home Assistant  
- Tater running  
- `tater_automations` installed and working  
- Home Assistant Companion App on your phone  
- A camera entity (for example `camera.front_door_high`)

---

## ⚙️ Plugin Setup (Tater WebUI)

Open **Tater WebUI → Plugins → Phone Events Alert** and configure the following:

### Required Settings

| Setting | Description |
|------|------------|
| HA Base URL | URL of your Home Assistant instance |
| HA Token | Long-Lived Access Token from Home Assistant |
| Notify Service | Example: `notify.mobile_app_your_phone` |

### Behavior Settings

| Setting | What It Does |
|------|------------|
| Default Title | Notification title (e.g. “Front Door Alert”) |
| Cooldown Seconds | Minimum time between notifications |
| Default Priority | `critical`, `high`, `normal`, or `low` |

Critical is the loudest (best-effort) and is ideal for doorbells or security alerts.

---

## 🚨 Creating the Home Assistant Automation

This is intentionally **very simple**.

### Trigger

Use **any trigger you want**, for example:
- Camera motion detected  
- Person detected  
- Doorbell pressed  

---

### Action

Add an action:

**Action Type**  
Tater Automations → Call Tater automation tool  

**Tool**  
`phone_events_alert`  

**Arguments**
```yaml
camera: camera.front_door_high
```

That’s it. Nothing else is required.

<img width="1445" height="985" alt="Screenshot 2025-12-29 at 1 32 48 PM" src="https://github.com/user-attachments/assets/37a284b6-91c3-4727-ba80-7131021a4ab4" />

---

## 🧩 Optional Arguments (Advanced)

You normally do not need these, but they are available:

```yaml
camera: camera.front_door_high
area: front yard
priority: high
title: Front Door Activity
cooldown_seconds: 300
```

If omitted, the plugin uses the defaults you set in the WebUI.

---

## 📲 What the Notification Looks Like

Example notification text:

**Front Door Alert**  
A person wearing a dark jacket is standing near the front door holding a package.

The wording will vary slightly each time, but stays short and readable.

---

## 🧠 Design Philosophy

- Home Assistant triggers  
- Tater thinks  
- Tater rate-limits  
- Home Assistant just works  

No sensors to maintain  
No template errors  
No duplicated logic  

This keeps automations:
- Fast  
- Reliable  
- GPU-friendly  
- Easy to debug  

---

## 🧪 Common Mistakes

Avoid:
- Adding Jinja templates like `{{ trigger }}`
- Trying to store results in `input_text`
- Adding unnecessary arguments

You only need:
```yaml
camera: camera.front_door_high
```

---

## 🥔 Final Notes (Tater Wisdom)

Tater once tried routing *everything* through AI.  
It was loud.  
It was expensive.  
It was… not a good idea.

This plugin does **one thing**, and does it **really well**.
