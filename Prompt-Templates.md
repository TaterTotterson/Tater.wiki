# Prompt Templates & Tater Compatibility

## Quick Fix
If you are getting bad or unexpected outputs from Tater when using anything other than Ollama, you may need to use a **correct prompt template** for your app.

- ✅ **Ollama** – No changes needed.  
- ⚠ **LM Studio / LocalAI / Others** – Must use a compatible template.  
- 📂 Known working templates for multiple apps:  
  [https://github.com/MasterPhooey/Tater/tree/main/Prompt-Templates](https://github.com/MasterPhooey/Tater/tree/main/Prompt-Templates)

---

## What is a Prompt Template?
A **prompt template** is the formatting that wraps your conversation history before it’s sent to the model.  
Different OpenAI-compatible backends (Ollama, LM Studio, LocalAI, etc.) use different templates to present system, user, and assistant messages to the model.

If your template is wrong for Tater, you may see:
- The model parroting “waiting” status messages instead of continuing.
- Trailing <|im_end|> or other role markers in the output.
- Errors like:
  Conversation roles must alternate user/assistant/user/assistant...
- Ignoring system instructions.
- Producing normal chat text instead of JSON/function calls for plugins.

---

## Why Ollama “Just Works” (Usually)
Ollama ships model-specific templates that:
- Normalize message order (user/assistant alternation).
- Merge or hide status lines.
- Ensure tool/JSON instructions are the last thing the model sees.
- Stop generation before closing markers like <|im_end|>.

**Note:** Ollama already handles these template issues internally. You do not need to adjust templates for Ollama.

---

## LM Studio & Other Servers
LM Studio uses **Prompt Templates** you can edit yourself.  
If your template doesn’t handle role alternation or put tool instructions in the right spot, Tater’s plugin calls will misbehave.

**Example Problem:**
With a default ChatML template, the model might see:
assistant: Only output this waiting message...
assistant: {function schema here}  
…and just echo the first assistant line instead of producing the JSON.

---

## Fixing It: “Tater ChatML (Functions)” Template
If you’re using LM Studio, set the template to **Custom (Jinja)**:

```
{{ bos_token }}
{% for m in messages %}
  {% if m.role == 'system' and m.content %}
<|im_start|>system
{{ m.content }}
<|im_end|>
  {% elif m.role == 'user' and m.content %}
<|im_start|>user
{{ m.content }}
<|im_end|>
  {% elif m.role == 'assistant' and m.content %}
<|im_start|>assistant
{{ m.content }}
<|im_end|>
  {% endif %}
{% endfor %}

<|im_start|>system
When a tool/function is implied by the conversation or schema, reply ONLY with a single JSON object:
{"function":"<name>","arguments":{...}}
No commentary, no markdown, no code fences, no extra keys.
If no tool is implied, answer normally.
<|im_end|>

<|im_start|>assistant
```

**Additional Stop Strings:**
```
<|im_end|>  
<|im_start|>
<|file_separator|>
```

---

## Troubleshooting Table

| Symptom | Likely Cause | Fix |
|---------|--------------|-----|
| Model repeats the waiting/status message instead of running the tool | Template ends history with that assistant message | Append tool/JSON instruction after history in template |
| Model outputs `<|im_end|>` in chat | No stop strings set, or assistant turn closed in template | Add `<|im_end|>` and `<|im_start|>` to stop strings; don’t close the assistant turn in the template |
| Error: `Conversation roles must alternate...` | Template or history sends two of same role in a row | Use a template that merges consecutive same-role messages or normalize history |
| Model ignores `system` instructions | Model/template doesn’t support `system` role | Use an Instruct/chat model and verify `system` is rendered in template |
| Model outputs normal chat instead of JSON | Base model or wrong template type | Use Instruct/chat model and JSON/tool-friendly template (Functions support) |

---

## Known Good Prompt Templates

### Ollama
- **No changes needed.** Ollama ships with optimized, model-specific templates that handle role alternation, tool/JSON calling, and stop strings internally.

### LM Studio
- **Recommended:** “Tater ChatML (Functions)” template (above) for Instruct/chat models.  
- **Stop Strings:** `<|im_end|>` and `<|im_start|>`  
- **Model Types:** LLaMA 3 Instruct, Mistral Instruct, Gemma Instruct, Phi-3 Instruct.  
- **Avoid:** Base/pretrain models — they often echo system messages.

### LocalAI
- Works with the same “Tater ChatML (Functions)” template, but may need stop strings adjusted depending on model format.  
- If function calls output extra commentary, append the JSON/tool instruction at the end of the template as with LM Studio.

---

## Key Takeaways
- Always use an Instruct/chat model for Tater (base/pretrain models will echo system text).
- For any backend besides Ollama, verify:
  - User/assistant alternation is correct.
  - Tool/JSON instructions appear after chat history.
  - Closing role markers are cut off with stop strings, not left in output.
- If outputs look wrong, 99% of the time it’s the prompt template — not Tater’s code.