# Using Tater’s Events Query Brief Plugin to Show “Outside Events Last 12 Hours” in Home Assistant”
<img alt="image" src="https://github.com/user-attachments/assets/2fb62e1a-ee73-40b0-8c6f-e8d77f338e95" />


# Home Assistant Automation Event Summaries, Weather Briefs & Daily Greetings  
### Updated for **tater_automations**

This guide explains the **new, recommended way** to run Tater’s automation plugins from Home Assistant using the **tater_automations** custom integration.

Instead of building REST sensors or curl commands, everything is now done cleanly in the **Home Assistant Automation UI**.

---

## What This Covers

You will use **tater_automations** for:

- **Events Query (Brief)** → `events_query_brief`
- **Weather Brief** → `weather_brief`

Daily greetings are still best handled by the normal Conversation endpoint unless you add a dedicated greeting automation plugin.

---

## Prerequisites

Make sure you have:

- Tater running and reachable on your network
- Automations platform enabled in Tater (default port **8788**)
- These plugins enabled in Tater:
  - Events Query (Brief)
  - Weather Brief
- HACS installed in Home Assistant
- **tater_automations** installed and configured

---

## Enable the Automations Platform in Tater

In the Tater WebUI:

1. Go to **Platforms**
2. Select **Automations**
3. Enable the platform
4. Confirm the bind port (default: **8788**)

Optional health check:

```
http://10.4.20.173:8788/tater-ha/v1/health
```

---

## Install & Configure tater_automations (HACS)

1. Open **HACS → Integrations**
2. Click **Explore & Download Repositories**
3. Search for **Tater Automations**
4. Download and restart Home Assistant
5. Go to **Settings → Devices & Services → Add Integration**
6. Select **Tater Automations**
7. Enter:
   - **Host:** `10.4.20.173`
   - **Port:** `8788`

After this, a new automation action appears:

**Tater Automations → Call Tater automation tool**

---

## What Changed (Old vs New)

### Old Method
- REST sensors
- Manual JSON payloads
- YAML editing
- curl-style requests

### New Method
- Home Assistant Automation UI
- Select tool + arguments
- No REST sensors
- No manual JSON

---

## Recommended Pattern for Dashboard Summaries

To display summaries on dashboards, store results in **helpers**.

### Create Helpers

Create two **Text helpers**:

- `input_text.outside_events_summary`
- `input_text.weather_summary`

---

## Automation: Events Summary

### Trigger
- Time pattern (for example: every 3 hours)

### Action 1 — Call Tater
- Action: **Tater Automations → Call Tater automation tool**
- Tool:
  ```
  events_query_brief
  ```
- Arguments:
  ```
  area: outside
  timeframe: last_24h
  query: What happened outside in the last 24 hours?
  ```

### Action 2 — Store Result
- Service: `input_text.set_value`
- Entity:
  ```
  input_text.outside_events_summary
  ```
- Value:
  ```
  {{ tater_result.result | truncate(240, True, '…') }}
  ```

---

## Automation: Weather Brief

### Trigger
- Time pattern (for example: every 6 hours)

### Action 1 — Call Tater
- Tool:
  ```
  weather_brief
  ```
- Arguments:
  ```
  hours: 12
  query: Give a brief summary of the weather outside over the last 12 hours.
  ```

### Action 2 — Store Result
- Entity:
  ```
  input_text.weather_summary
  ```
- Value:
  ```
  {{ tater_result.result | truncate(240, True, '…') }}
  ```

---

## Dashboard Cards

### Events Card
```
{{ states('input_text.outside_events_summary') }}
```

### Weather Card
```
{{ states('input_text.weather_summary') }}
```

---

## Daily Greetings

Daily greetings should continue using the **regular Home Assistant Conversation endpoint**.

This keeps:
- Conversational tone
- Time-of-day awareness
- Separation from automation-safe summaries

If desired, a future `daily_greeting_brief` automation plugin can replace this.

---

## Summary

- `events_query_brief` and `weather_brief` now run through **tater_automations**
- Automations are created entirely in the Home Assistant UI
- Results are stored in helpers for dashboards
- No REST sensors or curl commands required
- Clean separation between automation logic and conversation output

This is the recommended setup going forward.