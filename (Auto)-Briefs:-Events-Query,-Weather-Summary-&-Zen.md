# Storing Automation Results in Home Assistant (New Method)

`tater_automations` tools generate **short, automation-safe text summaries**.
Instead of returning values that Home Assistant must template or parse,
Tater plugins can now **write results directly to Home Assistant helpers**.

This keeps automations:
- Simple
- UI-only (no YAML required)
- Fast
- GPU-friendly

---

## Recommended: `input_text` Helpers

`input_text` helpers are the preferred storage method for automation summaries.

They are ideal for:
- `events_query_brief`
- `weather_brief`
- `zen_message_of_the_day`
- Dashboard cards
- Notifications
- Scripts

---

## Create an `input_text` Helper

1. Go to **Settings → Devices & Services → Helpers**
2. Click **Add Helper**
3. Choose **Text**
4. Name it something like:
   - `input_text.event_brief`
   - `input_text.weather_brief`
   - `input_text.zen_message`
5. Set **Maximum length** to `255`
6. Save

---

## Two Ways to Configure Where Results Are Stored

You can tell Tater **where to store the result** in **either** place:

### Option A: Set It Once in Tater WebUI (Recommended)

In **Tater WebUI → Plugin Settings**, enter:

- `INPUT_TEXT_ENTITY: input_text.event_brief`

This becomes the **default destination** for that plugin.
Your automations do not need to specify it again.

---

### Option B: Pass It Per Automation (Override)

You can also pass the target helper **directly in the automation action**.
This overrides the WebUI setting.

Example:
```yaml
input_text_entity: input_text.event_brief
```

---

## Example: Events Query (Brief)

### Automation Action

- Action type: **Tater Automations → Call Tater automation tool**
- Tool: `events_query_brief`
- Arguments:
```yaml
timeframe: today
area: front yard
query: brief summary
input_text_entity: input_text.event_brief
```

The plugin writes directly to:
```
input_text.event_brief
```

No follow-up actions required.

---

## Example: Weather Brief

### Automation Action

- Tool: `weather_brief`
- Arguments:
```yaml
hours: 12
query: brief weather summary
input_text_entity: input_text.weather_brief
```

---

## Example: Zen Message of the Day

The Zen plugin generates a **short, peaceful AI-generated message**
that changes daily.

### Automation Action

- Tool: `zen_message_of_the_day`
- Arguments:
```yaml
input_text_entity: input_text.zen_message
```

---

## Displaying Results on a Dashboard

Example **Markdown card**:

```jinja
### 🌿 Front Yard Activity
{{ states('input_text.event_brief') or 'No activity yet.' }}

### ☀️ Weather
{{ states('input_text.weather_brief') or 'No weather summary yet.' }}

### 🧘 Zen Message
{{ states('input_text.zen_message') or 'Take a breath.' }}
```

---

## Why This Design

- Home Assistant owns **state**
- Tater owns **thinking**
- Automations stay **simple and visual**
- No sensors, no REST hacks, no templates
- No AI router inside HA
- Your GPU doesn’t get hammered anymore 😄

This is the cleanest and most reliable way to run **AI-powered automations**
inside Home Assistant.