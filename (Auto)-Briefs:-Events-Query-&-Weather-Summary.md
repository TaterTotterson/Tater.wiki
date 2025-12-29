# Storing Automation Results in Home Assistant

`tater_automations` tools return **short text results**, but Home Assistant must decide
*where that text is stored or used*.  
This is intentional — Tater runs the automation logic, while Home Assistant owns state.

For most use cases, the **recommended solution** is an `input_text` helper.

---

## Recommended: `input_text` Helpers

`input_text` helpers are simple, UI-friendly, and perfect for automation-safe summaries.

They work especially well with:
- `events_query_brief`
- `weather_brief`
- Daily summaries
- Dashboard cards

---

## Create an `input_text` Helper

1. Go to **Settings → Devices & Services → Helpers**
2. Click **Add Helper**
3. Choose **Text**
4. Name it something like:
   - `input_text.front_yard_events_brief`
5. Set **Maximum length** to `255`
6. Save

---

## Using `input_text` in an Automation

### Example: Store a Brief Events Summary

1. **Trigger**
   - Any trigger you want (motion, schedule, etc.)

2. **Action 1**
   - Action type: **Tater Automations → Call Tater automation tool**
   - Tool: `events_query_brief`
   - Arguments:
     ```yaml
     area: front yard
     timeframe: today
     query: brief front yard activity summary
     ```

3. **Action 2**
   - Action type: **Input Text → Set value**
   - Target: `input_text.front_yard_events_brief`
   - Value:
     ```jinja
     {{ trigger.json.result }}
     ```
<img alt="Screenshot 2025-12-28 at 10 15 01 PM" src="https://github.com/user-attachments/assets/9b61dcf8-0106-4975-8de7-b6ef439e7876" />

---

## Example: Weather Brief Storage

1. **Action**
   - Tool: `weather_brief`
   - Arguments:
     ```yaml
     hours: 12
     query: brief weather summary
     ```

2. **Store Result**
   - Input text: `input_text.weather_brief`
   - Value:
     ```jinja
     {{ trigger.json.result }}
     ```

---

## Displaying the Result on a Dashboard

Example Markdown card:

```jinja
### Front Yard Activity
{{ states('input_text.front_yard_events_brief') or 'No activity yet.' }}
```

---

## Why This Design

- Keeps **Home Assistant in control of state**
- Avoids sensor-length limits and YAML hacks
- Works cleanly with UI automations
- Makes automation results reusable across dashboards and scripts

This approach keeps automations **fast, predictable, and GPU‑friendly**, while letting
Tater focus purely on doing the work.