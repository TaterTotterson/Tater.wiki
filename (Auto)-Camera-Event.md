# camera_event — Automation Plugin Guide

The **camera_event** plugin is used inside Home Assistant automations to
capture a camera snapshot when something happens (motion, state change, etc.),
analyze it with Vision AI, and store a **durable event** that can be queried later
using Tater’s event tools.

This plugin is **automation-only** and is designed to be used from the
**Tater Automations → Call Tater automation tool** action.

---

## What camera_event Does

When triggered, the plugin will:

1. Capture a still image from a Home Assistant camera  
2. Describe the scene using a Vision-capable LLM  
3. Store the event in Redis under a per-area key  
   Example:
   ```
   tater:automations:events:front_yard
   ```
4. Apply a per-camera cooldown to prevent spam  
5. Make the event available to:
   - `events_query`
   - `events_query_brief`
   - Voice and chat queries via Tater

---

## Tool Name

```
camera_event
```

> ⚠️ The tool name **must exactly match** the plugin name in Tater.

---

## Required Arguments

| Argument | Description | Example |
|--------|------------|---------|
| `area` | Human-friendly area name used for storage | `front yard` |
| `camera` | Home Assistant camera entity | `camera.front_door_high` |

The `area` value is automatically converted into a slug and used as the
event storage source:
```
front yard → front_yard
```

---

## Example 1: Motion-Based Automation (UI Only)

**Trigger**
- Platform: `State`
- Entity: `binary_sensor.front_door_motion`
- To: `on`

**Action**
- Action type: **Tater Automations → Call Tater automation tool**
- Tool:
  ```
  camera_event
  ```
- Arguments:
  ```
  area: front yard
  camera: camera.front_door_high
  ```

No YAML editing is required.

---

## Example 2: Door Sensor + Camera

Trigger a snapshot when a door opens.

**Trigger**
- Platform: `State`
- Entity: `binary_sensor.front_door_contact`
- To: `on`

**Action**
- Action type: **Tater Automations → Call Tater automation tool**
- Tool:
  ```
  camera_event
  ```
- Arguments:
  ```
  area: front door
  camera: camera.front_door_high
  ```

---

## Cooldown Behavior

Each camera has an automatic cooldown to avoid repeated events.

- Default: **30 seconds**
- Configurable in Tater Web UI:
  ```
  Plugins → Camera Event → Per-Camera Cooldown
  ```

If the same camera fires again during the cooldown window, the event is skipped.

---

## Where Events Are Stored

Events are stored per-area using this Redis key pattern:

```
tater:automations:events:<area_slug>
```

Examples:
```
front yard  → tater:automations:events:front_yard
front door  → tater:automations:events:front_door
garage      → tater:automations:events:garage
```

---

## How These Events Are Used Later

Once stored, events can be queried with:

- `events_query`
- `events_query_brief`

Example queries:
- “What happened at the front door today?”
- “Was there anyone in the front yard?”
- “Anything happen outside last night?”

---

## Best Practices

- Use consistent area names (`front yard`, `front door`, `back yard`)
- Match the camera to the physical area
- Pair with motion, contact, or occupancy triggers
- Let `events_query_brief` summarize events for dashboards or sensors

---

## Common Mistakes

❌ Using a tool name that doesn’t match the plugin  
❌ Forgetting to include `area`  
❌ Passing a non-camera entity as `camera`  
❌ Expecting output text (this plugin stores events; it does not return text)

---

## Summary

The **camera_event** plugin is the foundation of Tater’s automation-based
event timeline. It turns raw motion into meaningful, searchable history
that other tools and voice queries can understand.
