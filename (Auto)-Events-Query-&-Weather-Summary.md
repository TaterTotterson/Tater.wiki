# Home Assistant Automation Summaries & Weather Briefs with Tater

This guide explains how to use **Tater Automations** together with the automation plugins to create clean, automation‑safe summaries in Home Assistant **without YAML or REST sensors**.

Everything is done through the Home Assistant UI using the **Tater Automations** custom integration.

---

## What This Setup Does

With this setup you can:

- Store and summarize camera and doorbell events
- Generate short, dashboard‑safe event summaries
- Generate brief weather summaries from Home Assistant sensors
- Use automation outputs directly in dashboards, notifications, and scripts
- Keep automation logic separate from conversational chat

All automation tools return **short, predictable text** suitable for Home Assistant.

---

## Requirements

Before starting, make sure you have:

- Tater running and reachable from Home Assistant
- The **Automations platform** enabled in Tater
- The **tater_automations** custom integration installed in Home Assistant
- Relevant automation plugins enabled in Tater:
  - `events_query_brief`
  - `weather_brief`
  - (and any event‑producing plugins like `camera_event` or `doorbell_alert`)

---

## Enable the Automations Platform in Tater

In the Tater Web UI:

1. Go to **Platforms**
2. Select **Automations**
3. Enable the platform
4. Confirm the bind port (default: `8788`)

Optional health check in a browser:

```
http://<tater-host>:8788/tater-ha/v1/health
```

---

## Install tater_automations in Home Assistant

1. Open **HACS**
2. Add the Tater Automations repository
3. Install **Tater Automations**
4. Restart Home Assistant

After restart, you will see **Tater Automations** available in:

**Settings → Devices & Services → Add Integration**

---

## Using Tater Automations in Home Assistant

Once installed, Home Assistant provides a new action:

**Tater Automations → Call Tater automation tool**

This action has two fields:

- **Tool** – the automation plugin name
- **Arguments** – key/value inputs for the tool

No YAML is required.

---

## Events Query (Brief)

### Tool Name
```
events_query_brief
```

### What It Does
Returns a very short summary of stored household events for dashboards, sensors, or notifications.

### Common Arguments
```
area: front yard
timeframe: today
query: what happened in the front yard today
```

### Example Automation

**Trigger**
- Time pattern (every 3 hours)
- Or any event you choose

**Action**
- Call Tater automation tool
- Tool: `events_query_brief`
- Arguments:
  - `area`: `front yard`
  - `timeframe`: `today`
  - `query`: `front yard activity today`

The returned text can be used directly in dashboards or notifications.

---

## Weather Brief

### Tool Name
```
weather_brief
```

### What It Does
Generates a short summary of recent weather conditions using Home Assistant sensors.

### Common Arguments
```
hours: 12
query: what was the weather like outside
```

### Example Automation

**Trigger**
- Time pattern (every 6 hours)

**Action**
- Call Tater automation tool
- Tool: `weather_brief`
- Arguments:
  - `hours`: `12`
  - `query`: `weather summary`

The result is safe to store in sensors or display on dashboards.

---

## Daily or Periodic Summaries

You can combine these tools with:

- Time‑based triggers
- Startup triggers
- Dashboard refresh automations
- Notifications
- Voice announcements

Because the output is short and predictable, it works well everywhere in Home Assistant.

---

## Best Practices

- Use **Brief** plugins for automations and dashboards
- Use conversational plugins only for chat or voice
- Update summaries every 2–6 hours for best results
- Let event‑producing plugins (camera, doorbell) handle storage
- Let query plugins handle summarization

---

## Summary

With **Tater Automations** you can:

- Build powerful AI‑assisted automations
- Avoid YAML and REST complexity
- Keep dashboards fast and readable
- Scale automations without GPU overload

This is the recommended way to integrate Tater with Home Assistant going forward.