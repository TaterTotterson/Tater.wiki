How to Build the “Tater” Shortcut

This guide shows you how to create a Siri Shortcut that sends your voice directly to Tater’s new HomeKit platform and speaks the reply back through Siri or your HomePod.

────────────────────────────────────────
1. Create a new shortcut
────────────────────────────────────────
• Open the Shortcuts app on your iPhone or iPad.  
• Tap the “+” button → “New Shortcut”.  
• Tap the name at the top and rename it to: Ask Tater  
• (Optional) Add to Home Screen or add a Siri phrase, like “Ask Tater”.

────────────────────────────────────────
2. Add: Dictate Text
────────────────────────────────────────
Tap “Add Action” → search: **Dictate Text**  
Configure:
• Language: whatever you prefer  
• Stop Listening: **After Pause**  
This step lets you speak your full prompt directly to Tater.

(This action has no text field—Siri listens when the shortcut runs.)

────────────────────────────────────────
3. Add: Get Contents of URL
────────────────────────────────────────
Tap “+” → search: **Get Contents of URL**

Configure it:
• URL:  
  http://YOUR-TATER-IP:8789/tater-homekit/v1/message  
  (Example: http://10.4.20.173:8789/tater-homekit/v1/message)

• Method: **POST**  
• Request Body: **JSON**

Tap “Add New Field” twice and set:

Field 1:
  • Key: text  
  • Value: tap the magic variable button → choose **Dictated Text**

Field 2:
  • Key: session_id  
  • Value: a unique ID string  
    Example: "iphone"

(Each device can have its own session so conversations don’t mix.)

────────────────────────────────────────
4. (Optional) Add authentication header
────────────────────────────────────────
Only needed if you enabled AUTH_TOKEN in Tater’s HomeKit settings.

Inside Get Contents of URL:
• Tap “Headers”  
• Add:
    Key: X-Tater-Token  
    Value: your password/token

────────────────────────────────────────
5. Add: Get Dictionary Value
────────────────────────────────────────
Tap “+” → search: **Get Dictionary Value**

Configure:
• Dictionary: choose the result of “Get Contents of URL”
• Key: reply

This extracts the text response Tater sends back:
{ "reply": "…" }

────────────────────────────────────────
6. Add: Speak Text
────────────────────────────────────────
Tap “+” → search: **Speak Text**

Configure:
• Text: use the Dictionary Value from step 5  
• Speaking Rate: your preference  
• Voice: your preference

This is what Siri says back to you (or your HomePod speaks).

────────────────────────────────────────
7. Test your shortcut
────────────────────────────────────────
Tap the ► Run button.  
Speak: “What’s the weather like on Mars?”  
Or: “Ask Tater to summarize this movie title…”

You should see:
• Dictate Text listens  
• Shortcut sends your message to Tater  
• Tater replies  
• Siri speaks the reply

────────────────────────────────────────
8. Add Siri phrase (optional)
────────────────────────────────────────
Tap the shortcut → “i” (info icon) → “Add to Siri”

Say a trigger phrase such as:
• “Ask Tater”
• “Talk to Tater”
• “Tater time”

Now you can say:
“Hey Siri, Ask Tater … <your prompt>”

────────────────────────────────────────
9. Using with HomePods
────────────────────────────────────────
No extra steps needed — if the shortcut is on your iPhone:
• Say: “Hey Siri, Ask Tater <your question>”  
The HomePod hands off to your iPhone, your shortcut runs, and the HomePod speaks Tater’s answer.

────────────────────────────────────────
Finished!
────────────────────────────────────────
You now have a full Siri → Shortcut → Tater → Siri round-trip working.