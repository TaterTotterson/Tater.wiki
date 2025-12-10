# Using Tater’s Events Query Brief Plugin to Show “Outside Events Last 12 Hours” in Home Assistant”
<img alt="image" src="https://github.com/user-attachments/assets/2fb62e1a-ee73-40b0-8c6f-e8d77f338e95" />


# Home Assistant Automation Event Summaries & Daily Greetings with Tater

This guide explains how to use the Tater Home Assistant Automations bridge together with the Events Query Brief plugin to keep Home Assistant dashboard cards updated automatically with short, automation-safe summaries of recent activity.

It also covers how to add a separate Daily Greeting sensor using the standard Home Assistant message endpoint for friendly, time-aware messages.

The end result:
- Automation-safe summaries (under 255 characters) for dashboards and sensors
- Friendly greetings that change based on the time of day
- Clean separation between automation logic and conversational output

---

## Prerequisites

Before starting, make sure you have:

- Tater running and accessible on your network
- The Automations platform enabled in Tater
- The Events Query Brief plugin installed and enabled
- Home Assistant running and able to reach the Tater host
- Events already being stored (camera_event, doorbell_alert, etc.)

In this example, the Tater Automations bridge is reachable at:

http://10.4.20.173:8788

Adjust the address or port if your setup differs.

---

## How This Works

High-level flow for automation summaries:

- Home Assistant periodically sends a natural-language request using a REST sensor
- The Tater Automations bridge receives the request
- Tater routes the request through the Events Query Brief automation plugin
- Stored events are queried across relevant areas
- A very short summary is generated (automation-safe length)
- The summary is returned as JSON
- Home Assistant stores the result in a sensor
- A dashboard card displays the sensor value

This flow is designed for automation and dashboards, not chat output.

---

## Enable the Automations Bridge in Tater

In the Tater WebUI:

1. Go to Platforms
2. Select Automations
3. Enable the platform
4. Confirm the bind port is set to 8788 (or your chosen port)

You should see log output confirming the bridge is listening.

You can verify connectivity by opening:

http://10.4.20.173:8788/tater-ha/v1/health

A healthy response confirms the bridge is running.

---

## Enable the Events Query Brief Plugin

In Tater:

1. Go to Plugins
2. Find Events Query Brief
3. Enable it
4. Confirm it is listed as automation-only

This plugin answers requests like:
“What happened outside in the last 12 hours?”

It always returns a short, automation-friendly string.

---

## Add an Automation Summary REST Sensor

Edit your configuration.yaml and add the following under the rest section.

```
rest:
  - resource: "http://10.4.20.173:8788/tater-ha/v1/message"
    method: POST
    timeout: 60
    headers:
      Content-Type: application/json
    payload: >
      {
        "text": "What happened outside in the last 12 hours?"
      }
    scan_interval: 10800
    sensor:
      - name: "Outside events last 12 hours"
        unique_id: "outside_events_last_12_hours"
        value_template: "{{ value_json.result | default('', true) | truncate(250, True, '…') }}"
        json_attributes:
          - result
```

Important details:

- Endpoint must be /tater-ha/v1/message
- Payload must include a text field
- Automations bridge returns JSON in the form { "result": "..." }
- HA limits sensor states to ~255 characters
- The plugin already enforces brevity; truncation adds extra safety

Restart Home Assistant after saving.

---

## Display the Automation Summary in a Dashboard Card

Create or edit a Markdown card with:

```
type: markdown
title: Phooey Protect
content: |
  {% set h = now().hour %}
  <b><span style="font-size: 1.3em;">
  {{ 'Today' if h >= 12 else 'Last night' }}
  </span></b>

  {{ states('sensor.outside_events_last_12_hours') or 'No events yet.' }}
```

The heading automatically adjusts based on the time of day.

---

## Add a Daily Greeting Sensor (Optional)

This uses the regular Home Assistant message endpoint (not automations) to generate a friendly, conversational greeting.

This is ideal for:
- Welcome messages
- Calming insights
- Morning vs evening tone shifts

```
rest:
  - resource: "http://10.4.20.173:8787/tater-ha/v1/message"
    method: POST
    timeout: 60
    headers:
      Content-Type: application/json
    payload: >
      {
        "text": "It is currently {{ now().strftime('%A, %B %d at %I:%M %p') }}. Generate a friendly greeting based on the time of day and include one short helpful or calming insight for today. Keep it brief."
      }
    scan_interval: 21600
    sensor:
      - name: "Daily greeting"
        unique_id: "tater_daily_greeting"
        value_template: "{{ value_json.response | truncate(250, True, '…') }}"
        json_attributes:
          - response
```

This sensor updates every 6 hours and always reflects Home Assistant’s local time.

---

## Changing Update Intervals

You can adjust scan_interval depending on freshness needs.

Examples:

3600   updates every hour  
10800  updates every 3 hours  
21600  updates every 6 hours  

Automation summaries generally work well at 2–6 hour intervals.

---

## Troubleshooting

If the automation sensor does not update:

- Confirm Automations platform is enabled
- Verify port 8788 is correct
- Ensure Events Query Brief is enabled
- Check Tater logs for automation routing errors

If the greeting sensor does not update:

- Confirm port 8787 is correct
- Verify value_json.response is used
- Ensure Tater Home Assistant platform is enabled

If Home Assistant reports a length error:

- Ensure you are using Events Query Brief
- Keep the truncate filter in place

---

## Summary

With this setup:

- Home Assistant queries Tater for short automation-safe summaries
- Stored events are turned into concise, readable updates
- Dashboard cards stay clean and informative
- A separate greeting sensor adds personality and warmth
- Automations and conversation remain cleanly separated

This creates a reliable, automation-first, AI-powered Home Assistant experience powered by Tater.