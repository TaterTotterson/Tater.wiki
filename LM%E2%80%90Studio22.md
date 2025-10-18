## 🧠 Using LM Studio with Tater

Tater works out-of-the-box with **Ollama** and **ChatGPT API** without any special prompt template setup.  
If you’re using **LM Studio**, you’ll likely need to tweak the **model’s Jinja prompt template** to match the minimal style Tater was developed on.

---

### Why this matters
- Tater’s plugins were developed and tested primarily on **Ollama**, which uses a clean, role/content–only prompt format under the hood.
- Many plugins expect predictable, compact AI output (especially those parsing JSON).
- LM Studio’s default templates (especially for Gemma 3) can add extra tokens, role names, or separators that can cause retries, malformed responses, or unexpected AI behavior.
- Matching the Ollama style in LM Studio improves compatibility and reduces weird output.

---

### If you’re using the recommended model Gemma 3 in LM Studio
Replace your Gemma 3 Jinja template with this minimal version:
```
{%- for m in messages %}
<start_of_turn>{{ 'model' if m.role == 'assistant' else m.role }}
{{ m.content }}<end_of_turn>
{%- endfor %}
<start_of_turn>model
```
This:
- Keeps behavior closer to Ollama’s formatting
- Avoids extra prompt noise
- Works well for JSON-heavy plugin responses

---

### Summary
- Ollama → No template changes needed.
- ChatGPT API → No template changes needed.
- LM Studio → Adjust template (see above) for maximum compatibility with Tater.
- Goal: Keep AI output consistent across all LLM backends so plugins behave the same.