# Using Tater’s Events Query Brief Plugin to Show “Outside Events Last 12 Hours” in Home Assistant”
<img alt="image" src="https://github.com/user-attachments/assets/2fb62e1a-ee73-40b0-8c6f-e8d77f338e95" />


# Home Assistant Automation Event Summaries, Weather Briefs & Daily Greetings with Tater

This guide explains how to use the Tater Home Assistant Automations bridge together with the Events Query Brief and Weather Query Brief plugins to keep Home Assistant dashboard cards updated automatically with short, automation-safe summaries.

It also covers adding a separate Daily Greeting sensor using the standard Home Assistant message endpoint for friendly, time-aware messages.

The end result:
- Automation-safe summaries (under 255 characters) for dashboards and sensors
- Brief weather summaries based on recent conditions
- Friendly greetings that change throughout the day
- Clean separation between automation logic and conversational output

---

## Prerequisites

Before starting, make sure you have:

- Tater running and accessible on your network
- The Automations platform enabled in Tater
- The Events Query Brief plugin installed and enabled
- The Weather Query Brief plugin installed and enabled
- Home Assistant running and able to reach the Tater host
- Events already being stored (camera_event, doorbell_alert, etc.)
- Weather sensors available in Home Assistant (temperature, wind, rain, etc.)

In this example, the Tater Automations bridge is reachable at:

http://10.4.20.173:8788

Adjust the address or port if your setup differs.

---

## How This Works

Automation summary flow:

- Home Assistant periodically sends a natural-language request using a REST sensor
- The Tater Automations bridge receives the request
- Tater routes the request to the appropriate automation plugin
- Stored data (events or weather readings) is analyzed
- A very short summary is generated (automation-safe length)
- The summary is returned as JSON
- Home Assistant stores the result in a sensor
- Dashboard cards display the result

This system is designed specifically for dashboards and automations, not chat conversations.

---

## Enable the Automations Bridge in Tater

In the Tater WebUI:

1. Go to Platforms
2. Select Automations
3. Enable the platform
4. Confirm the bind port is set to 8788 (or your chosen port)

You should see log output confirming the bridge is listening.

Optional health check:

http://10.4.20.173:8788/tater-ha/v1/health

---

## Enable Required Plugins

In Tater → Plugins:

Enable the following automation-only plugins:

- Events Query Brief
- Weather Query Brief

Both plugins are designed to return short, sensor-safe summaries and are only available through the Automations platform.

---

## Add Automation REST Sensors (Events + Weather)

Edit configuration.yaml and add or merge the following under the rest section.

This example shows both automation sensors together.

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

  - resource: "http://10.4.20.173:8788/tater-ha/v1/message"
    method: POST
    timeout: 60
    headers:
      Content-Type: application/json
    payload: >
      {
        "text": "Give a brief summary of the weather outside over the last 12 hours."
      }
    scan_interval: 10800
    sensor:
      - name: "Weather last 12 hours"
        unique_id: "weather_last_12_hours"
        value_template: "{{ value_json.result | default('', true) | truncate(250, True, '…') }}"
        json_attributes:
          - result
```

Important details:

- Endpoint must be /tater-ha/v1/message
- Payload must include a text field
- Automations bridge returns JSON in the form { "result": "..." }
- HA limits sensor states to ~255 characters
- The Brief plugins already limit output, truncation is added for safety

Restart Home Assistant after saving.

---

## Display Automation Summaries in Dashboard Cards

Example Markdown card for activity:

```
title: Phooey Protect
content: |
  {% set h = now().hour %}
  <b><span style="font-size: 1.3em;">
  {{ 'Today' if h >= 12 else 'Last night' }}
  </span></b>

  {{ states('sensor.outside_events_last_12_hours') or 'No events yet.' }}
```

Example Markdown card for weather:

```
title: Recent Weather
content: |
  {{ states('sensor.weather_last_12_hours') or 'No weather data yet.' }}
```

---

## Add a Daily Greeting Sensor (Optional)

This uses the regular Home Assistant message endpoint (not automations) to generate a friendly greeting.

This is ideal for:
- Welcome messages
- Morning vs evening tone changes
- Calm daily insights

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

Example Markdown card for activity:
```
# Hello {{ user }}
  <span style="font-size: 1.2em;">
  {{ states('sensor.daily_greeting') }}
  </span>
```
This sensor updates every 6 hours and uses Home Assistant’s local time for accuracy.

---

## Changing Update Intervals

You can adjust scan_interval depending on how fresh you want the data.

Examples:

3600   updates every hour  
10800  updates every 3 hours  
21600  updates every 6 hours  

Automation summaries generally work well at 2–6 hour intervals.

---

## Troubleshooting

If automation sensors do not update:

- Confirm Automations platform is enabled
- Verify port 8788 is correct
- Ensure the Brief plugins are enabled
- Check Tater logs for routing or plugin errors

If the greeting sensor does not update:

- Confirm port 8787 is correct
- Verify value_json.response is used
- Ensure the Home Assistant platform is enabled in Tater

If HA reports sensor length errors:

- Confirm you are using the Brief plugins
- Keep the truncate filter in place

---

## Summary

With this setup:

- Home Assistant queries Tater for short automation-safe summaries
- Stored events and recent weather are summarized cleanly
- Dashboard cards stay readable and stable
- A separate greeting sensor adds warmth and personality
- Automation logic and conversational output remain cleanly separated

This creates a reliable, automation-first, AI-powered Home Assistant experience powered by Tater.