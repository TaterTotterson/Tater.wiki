## 🔑 Setting Up Google API Access for the Web Search Plugin (WebUI Method)

Tater’s Web Search plugin uses the **Google Custom Search API**.  
You’ll need two things: a **Google Cloud API Key** and a **Custom Search Engine (CSE) ID** — both are entered directly in the WebUI.

---

### 1️⃣ Create a Google Cloud API Key

1. Go to **Google Cloud Console** → https://console.cloud.google.com/
2. In the top bar, click **Select a project** and create a new one (for example, “Tater Web Search”).
3. From the left menu, go to **APIs & Services → Library**.
4. Search for **Custom Search API** and click **Enable**.
5. Then go to **APIs & Services → Credentials**.
6. Click **Create Credentials → API key**.
7. Copy your new key — you’ll paste it into Tater’s WebUI as your **Google API Key**.

---

### 2️⃣ Create a Custom Search Engine (CSE)

1. Go to **Programmable Search Engine** → https://programmablesearchengine.google.com/
2. Click **Add** to create a new search engine.
3. Under “Sites to search,” type `*` to search the entire web.
4. Give your search engine a name and click **Create**.
5. Open your new search engine’s **Control Panel**.
6. Under **Setup**, toggle **Search the entire web** to **on**.
7. Copy your **Search engine ID** — you’ll paste it into Tater’s WebUI as your **Google CSE ID**.

---

### 3️⃣ Add Keys in Tater WebUI

1. Open the **Tater WebUI**.
2. Go to **Plugins → Web Search**.
3. Enter your:
   - **Google API Key** → from Google Cloud
   - **Google CSE ID** → from your Custom Search Engine
4. Click **Save Settings**.

That’s it! Tater can now search the web, pick the best link, and summarize the results right in your chat.