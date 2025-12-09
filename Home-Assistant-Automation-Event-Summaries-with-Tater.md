# Using Tater’s Events Query Brief Plugin to Show “Outside Events Last 12 Hours” in Home Assistant”
<img alt="image" src="https://github.com/user-attachments/assets/2fb62e1a-ee73-40b0-8c6f-e8d77f338e95" />

This guide explains how to use the Tater Home Assistant Automations bridge together with the Events Query Brief plugin to keep a Home Assistant dashboard card updated automatically with a short, automation-safe summary of recent activity.

The end result is a dashboard card that refreshes every few hours and shows a concise, AI-generated summary (under 255 characters) based on your stored Home Assistant events.

---

## Prerequisites

Before starting, make sure you have:

- Tater running and accessible on your network
- The Automations platform enabled in Tater
- The Events Query Brief plugin installed and enabled in Tater
- Home Assistant running and able to reach the Tater host over the network
- Events already being stored via camera, doorbell, or other automation plugins

In this example, the Tater Automations bridge is reachable at:

http://10.4.20.173:8788

If your address or port is different, adjust accordingly.

---

## How This Works

At a high level:

- Home Assistant periodically sends a natural-language request to Tater using a REST sensor
- The Tater Automations bridge receives the request
- Tater routes the request through the Events Query Brief automation plugin
- The plugin queries stored events across relevant areas
- A very short summary is generated (max 3 sentences, automation-safe length)
- The summary is returned to Home Assistant as JSON
- Home Assistant stores the result in a sensor
- A Markdown card displays the sensor value on your dashboard

This flow is designed specifically for automation and sensor use, not chat output.

---

## Enable the Automations Bridge in Tater

In the Tater WebUI:

1. Go to Platforms
2. Select Automations
3. Ensure the platform is enabled
4. Confirm the bind port is set to 8788 (or your chosen port)

You should see log output indicating that the Automations bridge is listening on the configured port.

You can optionally verify connectivity by opening this URL in a browser:

http://10.4.20.173:8788/tater-ha/v1/health

A healthy response confirms the bridge is running.

---

## Enable the Events Query Brief Plugin

In Tater:

1. Go to Plugins
2. Find Events Query Brief
3. Make sure it is enabled
4. Confirm it is listed as an automation-only plugin

This plugin is responsible for answering requests like “what happened outside in the last 12 hours” and returning a short, automation-friendly summary.

---

## Add a REST Sensor in Home Assistant

This step requires editing configuration.yaml.

Open configuration.yaml and add or merge the following under your existing rest section.
```
rest:
  - resource: "http://10.4.20.173:8788/tater-ha/v1/message"
    method: POST
    timeout: 60   # give Tater some time to think
    headers:
      Content-Type: application/json
    payload: >
      {
        "text": "What happened outside in the last 12 hours?"
      }
    scan_interval: 10800    # 3 hours in seconds
    sensor:
      - name: "Outside events last 12 hours"
        unique_id: "outside_events_last_12_hours"
        value_template: "{{ value_json.result | default('', true) | truncate(250, True, '…') }}"
        json_attributes:
          - result
```
Important details:

- The endpoint must be /tater-ha/v1/message
- The payload must include a field named text
- The Automations bridge returns JSON in the form { \"result\": \"...\" }
- Home Assistant limits sensor state strings to about 255 characters
- The plugin already keeps responses short, but the template adds extra safety

After saving the file:

1. Check the Home Assistant configuration for errors
2. Restart Home Assistant

After restart, you should see a sensor named sensor.outside_events_last_12_hours.

---

## Display the Result in a Dashboard Card

Edit or create a Markdown card on your Home Assistant dashboard with the following content.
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
This card will automatically update as the REST sensor refreshes and will adjust the heading based on the time of day.

---

## Changing the Update Interval

The scan_interval value controls how often Home Assistant polls Tater.

Examples:

3600   updates every hour  
1800   updates every 30 minutes  
10800  updates every 3 hours  

Adjust as needed to balance freshness and load.

---

## Troubleshooting

If the sensor does not update:

- Confirm the Automations platform is enabled in Tater
- Verify the IP address and port are correct
- Ensure the Events Query Brief plugin is enabled
- Check Tater logs for automation routing or plugin errors

If the sensor state is blank:

- Verify value_json.result is used (not response)
- Confirm the plugin is returning a string

If Home Assistant reports a length error:

- Confirm the correct plugin is being used (Events Query Brief)
- Keep the truncate filter in place as a safeguard

---

## Summary

With this setup:

- Home Assistant periodically asks Tater for a brief summary of recent activity
- Tater uses stored automation events to generate a short response
- The result is returned safely for use in sensors and templates
- A dashboard card displays a clean, readable summary with a dynamic heading

This creates a reliable, automation-first, AI-powered activity summary directly inside Home Assistant.