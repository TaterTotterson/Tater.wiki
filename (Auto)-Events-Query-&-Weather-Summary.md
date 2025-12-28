# Tater Automations – Brief Summary Plugins

This guide explains how to use Tater’s **Brief automation plugins** with the
`tater_automations` Home Assistant custom component.

These plugins are designed for **dashboards, automations, and sensors**, not chat.
They return **short, stable, automation-safe text** that won’t break Home Assistant limits.

Covered plugins:
- `events_query_brief`
- `weather_brief`

---

## What Are Brief Plugins?

Brief plugins are:
- Automation-only
- Non-chatty
- Under ~255 characters
- Plain text (no markdown)
- Optimized for dashboards and logic

They run **without routing through conversational AI**, keeping automations fast
and avoiding unnecessary GPU usage.

---

## Prerequisites

Before using these plugins, make sure you have:

- Tater running
- The **Automations platform** enabled in Tater
- The **tater_automations** custom component installed in Home Assistant
- Relevant plugins enabled in Tater’s WebUI

---

## Enable Automations in Tater

In the Tater WebUI:

1. Go to **Platforms**
2. Enable **Automations**
3. Confirm the bind port (default: `8788`)

---

## Enable the Brief Plugins

In **Tater → Plugins**, enable:

- **Events Query Brief**
- **Weather Brief**

Configure their settings as needed (sensors, defaults, etc.).

Once enabled, they are available to Home Assistant automations automatically.

---

## Using Brief Plugins in Home Assistant

All Brief plugins are called the same way:

1. Create a Home Assistant automation
2. Add any triggers you want
3. Add an **Action**
4. Choose **Tater Automations → Call Tater automation tool**
5. Enter:
   - **Tool**: plugin name
   - **Arguments**: optional (depends on plugin)

No YAML required.

---

# Events Query Brief

## Plugin Name
`events_query_brief`

## What It Does

Returns a **very short summary** of stored home events, such as:
- Camera motion
- Doorbell alerts
- Outdoor activity

Events are pulled from Tater’s event store and summarized safely for dashboards.

---

## Typical Uses

- “What happened outside today?”
- “Any activity at the front door?”
- Dashboard activity summaries
- Periodic automation updates

---

## Example Automation

**Tool**
```
events_query_brief
```

**Arguments**
```
area: front yard
timeframe: last_24h
query: anything happen outside?
```

All arguments are optional. If omitted, the plugin uses safe defaults.

---

# Weather Brief

## Plugin Name
`weather_brief`

## What It Does

Returns a **compact summary of recent weather conditions**, based on Home Assistant
weather sensors (temperature, wind, rain).

---

## Typical Uses

- Dashboard weather summaries
- Morning / evening updates
- Scheduled weather reports

---

## Example Automation

**Tool**
```
weather_brief
```

**Arguments**
```
hours: 12
query: weather summary
```

Both arguments are optional. Sensor entities are pulled from plugin settings.

---

## Multiple Triggers (Important)

If your automation has **multiple triggers**, Home Assistant will run the action
when **any single trigger fires**.

All triggers do **not** need to happen at the same time.

---

## Summary

With Brief plugins + `tater_automations`:

- No YAML REST sensors
- No AI routing overhead
- Faster automations
- Cleaner dashboards
- Easier setup

Just:
**Trigger → Call Tater automation tool → Done**

Tater keeps it brief on purpose 🥔