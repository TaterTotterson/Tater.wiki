# camera_event — Simple Automation Guide

The **camera_event** tool is used in Home Assistant automations to log
camera activity into Tater’s event timeline.

You use it when:
- A camera detects motion
- A door or sensor triggers
- You want Tater to remember *what happened* for later questions

This is done entirely in the Home Assistant UI — no YAML required.

---

## What This Automation Does

When your automation runs:

1. Home Assistant triggers (motion, door open, etc.)
2. Home Assistant calls **Tater Automations**
3. Tater runs the **camera_event** tool
4. A snapshot is analyzed and saved as a durable event
5. You can later ask:
   - “What happened at the front door today?”
   - “Was anyone in the front yard?”

---

## Prerequisites

Before creating the automation, make sure:

- ✅ **Tater Automations** integration is installed via HACS
- ✅ The **Automation Platform** is enabled and running in Tater
- ✅ The **camera_event** plugin is enabled in Tater Web UI

---

## Creating the Automation (UI Only)

### Step 1: Create a New Automation

In Home Assistant:
- Go to **Settings → Automations & Scenes**
- Click **Create Automation**
- Choose **Create new automation**

---

### Step 2: Add the Trigger

This can be *any* trigger you want.

Common examples:
- Motion detected
- Door opened
- Occupancy sensor turned on

Example:
- Trigger type: **State**
- Entity: `binary_sensor.front_door_motion`
- To: `on`

---

### Step 3: Add the Tater Action

1. Click **Add Action**
2. Choose **Tater Automations**
3. Select **Call Tater automation tool**

You will now see two fields:
- **Tool**
- **Arguments**

<img width="1445" height="985" alt="Screenshot 2025-12-28 at 3 50 05 PM" src="https://github.com/user-attachments/assets/b10d8ac8-714c-4ecc-8b33-95f490d76acf" />

---

### Step 4: Configure the Tool

#### Tool
```
camera_event
```

#### Arguments
```
area: front yard
camera: camera.front_door_high
```

That’s it.

<img width="1280" height="720" alt="Screenshot 2025-12-28 at 3 50 05 PM" src="https://github.com/user-attachments/assets/b10d8ac8-714c-4ecc-8b33-95f490d76acf" />
---

## What the Arguments Mean

| Field | Description |
|------|------------|
| `area` | Human-friendly area name (used for grouping events) |
| `camera` | Home Assistant camera entity to snapshot |

The `area` value is automatically converted into storage keys:
```
front yard → front_yard
front door → front_door
```

---

## Example: Front Door Motion

**Trigger**
- `binary_sensor.front_door_motion` → `on`

**Action**
- Tater Automations → Call Tater automation tool
- Tool: `camera_event`
- Arguments:
  ```
  area: front door
  camera: camera.front_door_high
  ```

---

## After It Runs

Once this automation fires:

- The event is stored by area
- You can ask Tater later:
  - “What happened at the front door today?”
  - “Was there anyone outside?”
- Dashboards and summaries can use `events_query_brief`

---

## Common Mistakes

❌ Tool name not exactly `camera_event`  
❌ Forgetting to include `area`  
❌ Using a non-camera entity as `camera`  

---

## Summary

To use **camera_event**:

1. Create any trigger you want
2. Add **Tater Automations → Call Tater automation tool**
3. Set:
   - Tool: `camera_event`
   - Arguments: `area` + `camera`

That’s all — Tater handles the rest.