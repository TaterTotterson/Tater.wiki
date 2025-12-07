# Using Tater with Home Assistant to Show “Front Yard Events Today”
<img width="1366" height="1024" alt="image" src="https://github.com/user-attachments/assets/2fb62e1a-ee73-40b0-8c6f-e8d77f338e95" />

This guide explains how to use the Tater Home Assistant bridge together with the Events Query plugin to keep a Home Assistant dashboard card updated automatically with a short summary of what happened in the front yard today.

The end result is a dashboard card that refreshes every few hours and shows a concise, AI-generated summary based on your stored Home Assistant events.

---

## Prerequisites

Before starting, make sure you have:

- Tater running and accessible on your network
- The Home Assistant platform enabled in Tater
- The Events Query plugin installed and enabled in Tater
- Home Assistant running and able to reach the Tater host over the network

In this example, Tater is reachable at:

http://10.4.20.173:8787

If your address or port is different, adjust accordingly.

---

## How This Works

At a high level:

- Home Assistant periodically sends a short text prompt to Tater using a REST sensor
- The Tater Home Assistant bridge receives the request
- Tater routes the prompt through the Events Query plugin
- The plugin summarizes recent front yard activity
- The summary is returned to Home Assistant
- Home Assistant stores the result in a sensor
- A Markdown card displays the sensor value on your dashboard

---

## Enable the Home Assistant Bridge in Tater

In the Tater WebUI:

1. Go to Platforms
2. Select Home Assistant
3. Ensure the platform is enabled
4. Confirm the bind port is set to 8787 (or your chosen port)
5. Verify any required Home Assistant settings such as base URL and access token

You should see log output indicating that the Home Assistant bridge is listening on the configured port.

You can optionally verify connectivity by opening this URL in a browser:

http://10.4.20.173:8787/tater-ha/v1/health

A healthy response confirms the bridge is running.

---

## Enable the Events Query Plugin

In Tater:

1. Go to Plugins
2. Find Events Query
3. Make sure it is enabled
4. Verify it supports the Home Assistant platform

This plugin is responsible for answering questions like what happened in the front yard today by summarizing stored event data.

---

## Add a REST Sensor in Home Assistant

This step requires editing configuration.yaml.

Open configuration.yaml and add or merge the following under your existing rest section.

```

rest:
  - resource: "http://10.4.20.173:8787/tater-ha/v1/message"
    method: POST
    timeout: 60   # give Tater some time to think
    headers:
      Content-Type: application/json
    payload: >
      {
        "text": "Very briefly (max 3 short sentences), what happened in the front yard today?"
      }
    scan_interval: 10800    # 3 hours in seconds
    sensor:
      - name: "Front yard events today"
        unique_id: "front_yard_events_today"
        # Shorten the state so HA doesn't complain about >255 chars
        value_template: "{{ value_json.response | truncate(250, True, '…') }}"
        # Keep the full answer as an attribute
        json_attributes:
          - response
```

Important details:

- The endpoint must be tater-ha/v1/message
- The JSON body must include a field named text
- Home Assistant limits sensor state strings to about 255 characters
- The value_template is intentionally short
- The full response is stored in the response attribute

After saving the file:

1. Check the Home Assistant configuration for errors
2. Restart Home Assistant

After restart, you should see a sensor named sensor.front_yard_events_today.

---

## Display the Result in a Dashboard Card

Edit or create a Markdown card on your Home Assistant dashboard with the following content.

type: markdown
title: Phooey Protect
content: |
  Front yard today:

  {{ state_attr('sensor.front_yard_events_today', 'response') }}

This card will update automatically whenever the REST sensor refreshes.

---

## Customizing the Prompt

You can tune the output by changing the text sent to Tater.

Examples:

What happened in the front yard in the last 4 hours? One short sentence.

Was there any activity in the front yard today? Yes or no with a short explanation.

Keeping the instruction explicit helps ensure responses stay short and dashboard-friendly.

---

## Changing the Update Interval

The scan_interval value controls how often Home Assistant polls Tater.

Examples:

3600  updates every hour  
1800  updates every 30 minutes  
10800 updates every 3 hours  

Adjust as needed for your setup.

---

## Troubleshooting

If the sensor state is unavailable:

- Confirm Tater is running
- Confirm the Home Assistant bridge is enabled
- Verify the IP address and port are correct

If Home Assistant reports that the sensor value is too long:

- Make the prompt more strict
- Ask for one sentence or a character limit

If you see an error about a missing text field:

- Ensure the payload uses text and not message or question

---

## Summary

With this setup:

- Home Assistant periodically asks Tater what happened in the front yard
- Tater uses the Events Query plugin to summarize activity
- The result is stored safely in a sensor attribute
- A Markdown card displays the latest summary automatically

This creates a clean, reliable, AI-powered front yard activity summary directly inside Home Assistant.