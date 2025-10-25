## 🔑 Setting Up Google API Access for the Web Search Plugin (WebUI Method)

Tater’s Web Search plugin uses the **Google Custom Search API** to look up information from the web and summarize it.  
You’ll need two values — both entered directly in the WebUI:

---

### 1️⃣ Create a Google Cloud API Key

1. Go to **Google Cloud Console** → https://console.cloud.google.com/  
2. Click **Select a project** at the top and create a new one (for example, “Tater Web Search”).  
3. In the left sidebar, navigate to **APIs & Services → Library**.  
4. Search for **Custom Search API** and click **Enable**.  
5. After enabling, go to **APIs & Services → Credentials**.  
6. Click **Create Credentials → API key**.  
7. Copy the key shown — you’ll paste this into the Tater WebUI as your **Google API Key**.

---

### 2️⃣ Create a Custom Search Engine (CSE)

1. Visit **Programmable Search Engine** → https://programmablesearchengine.google.com/  
2. Click **Add** to create a new search engine.  
3. Under **Sites to search**, enter `*` to allow searching the entire web.  
4. Name your search engine and click **Create**.  
5. Open the **Control Panel** for your new search engine.  
6. Under **Setup**, make sure **Search the entire web** is toggled **on**.  
7. Open your search page link — it will look like this:  
   https://cse.google.com/cse?cx=XXXXXXXXXXXXXXX  
   Copy the part **after `cx=`** — that’s your **Google CSE ID**.

---

### 3️⃣ Add Keys in Tater WebUI

1. Open the **Tater WebUI**.  
2. Navigate to **Plugins → Web Search**.  
3. Paste your:
   - **Google API Key** → from Google Cloud Console  
   - **Google CSE ID** → the value after `cx=` from your CSE link  
4. Click **Save Settings**.

Tater will now be able to search the web, fetch articles, and summarize them directly in chat.