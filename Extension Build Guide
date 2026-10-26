# Complete Guide: Building the NeuroBridge AI Companion Chrome Extension
*From Initializing a React + Vite Project to Active Webpage Context Detection with LangChain & Google Gemini*

---

## Table of Contents
1. [Architecture Overview](#1-architecture-overview)
2. [Step 1: Scaffolding the React + Vite Extension Project](#step-1-scaffolding-the-react--vite-extension-project)
3. [Step 2: Configuring Chrome Extension Manifest V3](#step-2-configuring-chrome-extension-manifest-v3)
4. [Step 3: Service Worker & Side Panel Behavior](#step-3-service-worker--side-panel-behavior)
5. [Step 4: FastAPI Backend CORS for Chrome Extensions](#step-4-fastapi-backend-cors-for-chrome-extensions)
6. [Step 5: Dynamic Authentication & Zero Hardcoded Data](#step-5-dynamic-authentication--zero-hardcoded-data)
7. [Step 6: How the Extension Detects What Is on the Active Webpage](#step-6-how-the-extension-detects-what-is-on-the-active-webpage)
8. [Step 7: Backend LangChain & Gemini Integration with Page Vision](#step-7-backend-langchain--gemini-integration-with-page-vision)
9. [Step 8: Neuro-Inclusive Accommodations for Cognitive Comfort](#step-8-neuro-inclusive-accommodations-for-cognitive-comfort)
10. [Step 9: Building & Loading into Google Chrome](#step-9-building--loading-into-google-chrome)

---

## 1. Architecture Overview

The **NeuroBridge Chrome Extension** is built as a persistent Manifest V3 Chrome Extension docked in the **Chrome Side Panel** (`chrome.sidePanel`). Unlike traditional popup extensions that close whenever a user clicks outside, a side panel remains open side-by-side with Jira, Gmail, Slack, or documentation.

```
┌────────────────────────────────────────────────────────────────────────┐
│                        GOOGLE CHROME BROWSER                           │
│                                                                        │
│  ┌───────────────────────────────────┐  ┌───────────────────────────┐  │
│  │         ACTIVE BROWSER TAB        │  │   NEUROBRIDGE SIDE PANEL  │  │
│  │                                   │  │   (React + Vite + Tailw.) │  │
│  │   Document DOM:                   │  │                           │  │
│  │   • document.title                │  │   [ Sensory Shield ]      │  │
│  │   • window.location.href          │  │   [ Clear Chat ]          │  │
│  │   • Selected text (highlight)     │  │                           │  │
│  │   • document.body.innerText       │  │   Messages & Checklists   │  │
│  └─────────────────▲─────────────────┘  │                           │  │
│                    │                     │   [⚡ Bite-Sized]         │  │
│                    │ chrome.scripting    │   [Attach Webpage]        │  │
│                    │ .executeScript()    │   [Ask Gemini...]         │  │
│                    │                     └─────────────┬─────────────┘  │
└────────────────────┼───────────────────────────────────┼────────────────┘
                     │                                   │
                     └─────────────────┐                 │ HTTP POST
                                       │                 │ (with page context)
                                       ▼                 ▼
                         ┌──────────────────────────────────────────────┐
                         │              FASTAPI BACKEND                 │
                         │          (http://localhost:8000)             │
                         │                                              │
                         │  • CORS matches chrome-extension://*         │
                         │  • PostgreSQL DB (seeds.sql fixtures)        │
                         │  • LangChain ChatGoogleGenerativeAI          │
                         │  • Gemini 2.5 Flash Inference Engine         │
                         └──────────────────────────────────────────────┘
```

---

## Step 1: Scaffolding the React + Vite Extension Project

### 1. Project Creation
Create the project folder within your workspace and initialize `package.json`:

```powershell
mkdir neurobridge-extension
cd neurobridge-extension
npm init -y
```

### 2. Dependencies
Install React, Vite, Lucide Icons, and Tailwind CSS:

```powershell
npm install react react-dom lucide-react
npm install -D vite @vitejs/plugin-react tailwindcss @tailwindcss/vite
```

### 3. Vite Configuration (`vite.config.js`)
Chrome extensions serve assets locally via the `chrome-extension://<id>/` protocol. In Vite, default root-relative paths (`/assets/index.js`) will fail. You must set `base: "./"` so that all script and stylesheet tags use relative paths:

```javascript
import { defineConfig } from "vite";
import react from "@vitejs/plugin-react";
import tailwindcss from "@tailwindcss/vite";
import { resolve } from "path";

export default defineConfig({
  plugins: [react(), tailwindcss()],
  base: "./", // CRITICAL for Chrome extensions: ensures relative paths
  build: {
    outDir: "dist",
    emptyOutDir: true,
    rollupOptions: {
      input: {
        index: resolve(__dirname, "index.html"),
      },
      output: {
        entryFileNames: "assets/[name]-[hash].js",
        chunkFileNames: "assets/[name]-[hash].js",
        assetFileNames: "assets/[name]-[hash].[ext]",
      },
    },
  },
});
```

### 4. Entry HTML (`index.html`)
The entry HTML must link to the React script. Under Manifest V3 Content Security Policy (CSP), **inline scripts (`<script>...</script>`) are strictly forbidden**. All JavaScript must be loaded via external module tags:

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>NeuroBridge AI Assistant</title>
  </head>
  <body class="bg-[#F7F8FB] antialiased select-none">
    <div id="root"></div>
    <script type="module" src="/src/main.jsx"></script>
  </body>
</html>
```

---

## Step 2: Configuring Chrome Extension Manifest V3

Create `public/manifest.json`. Anything placed in `public/` is copied directly into `dist/` during `npm run build`.

```json
{
  "manifest_version": 3,
  "name": "NeuroBridge AI Assistant",
  "version": "1.0.0",
  "description": "Neuro-inclusive cognitive companion and workplace accommodation assistant.",
  "permissions": [
    "sidePanel",
    "storage",
    "tabs",
    "scripting"
  ],
  "host_permissions": [
    "<all_urls>"
  ],
  "background": {
    "service_worker": "service-worker.js"
  },
  "side_panel": {
    "default_path": "index.html"
  },
  "action": {
    "default_title": "Open NeuroBridge Assistant"
  },
  "icons": {
    "16": "icons/icon16.png",
    "48": "icons/icon48.png",
    "128": "icons/icon128.png"
  }
}
```

### Explanation of Required Permissions
| Permission | Why It Is Needed |
| :--- | :--- |
| `"sidePanel"` | Registers the extension with Chrome's native side panel API. |
| `"storage"` | Persists authenticated session tokens and sensory settings in `chrome.storage.local`. |
| `"tabs"` | Queries the active browser tab to read its title, URL, and window status. |
| `"scripting"` | Programmatically injects content-reading functions into the active tab's DOM. |
| `"<all_urls>"` | Allows the assistant to inspect visible text on work applications (e.g. Jira, Docs, GitHub). |

---

## Step 3: Service Worker & Side Panel Behavior

Create `public/service-worker.js`:

```javascript
// Configure side panel behavior:
// Automatically open the side panel when the extension toolbar icon is clicked
chrome.sidePanel
  .setPanelBehavior({ openPanelOnActionClick: true })
  .catch((error) => console.error("Failed to enable side panel click behavior:", error));

chrome.runtime.onInstalled.addListener(() => {
  console.log("NeuroBridge AI Assistant extension installed successfully.");
});
```

---

## Step 4: FastAPI Backend CORS for Chrome Extensions

By default, FastAPI blocks incoming requests originating from Chrome extensions because the origin protocol is `chrome-extension://<id>`.

In [`neurobridge-backend/app/main.py`](file:///c:/Users/User/Desktop/capstone/neurobridge-backend/app/main.py), configure `CORSMiddleware` with `allow_origin_regex`:

```python
from fastapi.middleware.cors import CORSMiddleware

app.add_middleware(
    CORSMiddleware,
    allow_origins=settings.cors_origins,
    # Regex allows both local web servers and any chrome-extension origin:
    allow_origin_regex=r"^(chrome-extension://.*|http://(localhost|127\.0\.0\.1)(:\d+)?)$",
    allow_credentials=True,
    allow_methods=["*"],
    allow_headers=["*"],
)
```

---

## Step 5: Dynamic Authentication & Zero Hardcoded Data

### Architectural Rule
Never hardcode entity UUIDs in frontend code. Dynamic UUIDs are generated and validated in PostgreSQL (`seeds.sql`).

In [`neurobridge-extension/src/lib/extension-auth.js`](file:///c:/Users/User/Desktop/capstone/neurobridge-extension/src/lib/extension-auth.js):

```javascript
const SESSION_KEY = "neurobridge_extension_session";
export const API_BASE_URL = "http://localhost:8000";

export async function authenticateAsync(identifier, password) {
  const cleanId = String(identifier || "").trim().toLowerCase();

  try {
    const res = await fetch(`${API_BASE_URL}/api/auth/login`, {
      method: "POST",
      headers: { "Content-Type": "application/json" },
      body: JSON.stringify({ identifier: cleanId, password }),
    });

    if (res.ok) {
      const data = await res.json();
      const session = {
        id: data.id,           // User UUID from PostgreSQL
        userId: data.id,
        portalId: data.portal_id, // Employee or Employer UUID
        role: data.role,
        name: data.name,
        title: data.job,
        email: data.email,
        isLiveBackend: true,
      };
      await chrome.storage.local.set({ [SESSION_KEY]: session });
      return session;
    }

    const errData = await res.json().catch(() => ({}));
    throw new Error(errData.detail || "Invalid username or password");
  } catch (err) {
    if (err.message && err.message !== "Failed to fetch") throw err;
    throw new Error("Cannot connect to backend server. Please run 'py run_server.py'.");
  }
}
```

---

## Step 6: How the Extension Detects What Is on the Active Webpage

This is one of the most powerful features of the extension. It allows an employee with ADHD or autism to look at a dense email, Jira ticket, or specification and say:
> *"Can you summarize this page and list my top 3 priorities?"*

### Why standard Content Scripts are not enough
Content scripts run continuously in the background on every open tab, which wastes memory and triggers security warnings. Instead, we use **on-demand programmatic injection** via `chrome.scripting.executeScript`.

### Implementation: [`src/lib/page-context.js`](file:///c:/Users/User/Desktop/capstone/neurobridge-extension/src/lib/page-context.js)

```javascript
/**
 * Captures context from the user's active Chrome tab.
 * Extracts title, URL, and prioritized text (highlighted selection or readable body).
 */
export async function getActivePageContext() {
  // 1. Guard for environments where Chrome extension APIs are unavailable
  if (typeof chrome === "undefined" || !chrome.tabs || !chrome.scripting) {
    return null;
  }

  try {
    // 2. Query the currently active tab in the current browser window
    const [tab] = await chrome.tabs.query({ active: true, currentWindow: true });
    if (!tab || !tab.id) return null;

    // 3. Skip restricted browser-internal URLs that cannot be scripted
    const url = tab.url || "";
    if (
      url.startsWith("chrome://") ||
      url.startsWith("chrome-extension://") ||
      url.startsWith("edge://") ||
      url.startsWith("about:") ||
      url.startsWith("devtools://")
    ) {
      return {
        title: tab.title || "Browser System Page",
        url,
        text: "User is viewing a browser system or extension settings page.",
        isSelected: false,
      };
    }

    // 4. Inject a lightweight extractor function directly into the active tab's DOM
    const [execution] = await chrome.scripting.executeScript({
      target: { tabId: tab.id },
      func: () => {
        // Priority 1: Did the user highlight/select specific text on the page?
        const selection = window.getSelection()?.toString()?.trim();
        if (selection && selection.length > 5) {
          return {
            selected: true,
            text: selection.slice(0, 3500), // Limit character count for LLM token budget
          };
        }

        // Priority 2: Extract readable document text (excluding hidden scripts/styles)
        const bodyText = document.body?.innerText || "";
        return {
          selected: false,
          text: bodyText.slice(0, 3500),
        };
      },
    });

    const pageData = execution?.result;
    return {
      title: tab.title || "Active Page",
      url: tab.url || "",
      text: pageData?.text || "",
      isSelected: Boolean(pageData?.selected),
    };
  } catch (err) {
    console.warn("Could not capture active page context:", err);
    return null;
  }
}
```

### Auto-Detection in Composer
In [`EmployeeAssistantView.jsx`](file:///c:/Users/User/Desktop/capstone/neurobridge-extension/src/views/EmployeeAssistantView.jsx), the assistant automatically inspects the active page if the user's prompt mentions keywords like `"this page"`, `"summarize"`, `"this article"`, or `"this email"`, or if the user clicks the **"Attach Webpage"** button.

---

## Step 7: Backend LangChain & Gemini Integration with Page Vision

### 1. Schema Definition (`app/schemas/chat.py`)
Add `PageContext` to the incoming message payload:

```python
class PageContext(BaseModel):
    title: str | None = None
    url: str | None = None
    text: str | None = None

class SendMessageRequest(BaseModel):
    content: str
    length: Literal["short", "detailed"] = "short"
    page_context: PageContext | None = None
```

### 2. LangChain Generative AI Service (`app/services/assistant.py`)
Using `langchain-google-genai` and `ChatGoogleGenerativeAI(model="gemini-2.5-flash")`:

```python
from langchain_google_genai import ChatGoogleGenerativeAI
from langchain_core.messages import HumanMessage, SystemMessage

async def generate_assistant_reply(
    user_text: str,
    length: str = "short",
    conversation_history: list[dict] | None = None,
    page_context: dict | None = None,
) -> dict:
    # 1. Initialize Gemini LLM via LangChain
    llm = ChatGoogleGenerativeAI(
        model="gemini-2.5-flash",
        google_api_key=settings.gemini_api_key,
        temperature=0.3,
    )

    # 2. Build Neuro-Inclusive Persona Instructions
    system_prompt = (
        "You are NeuroBridge, a compassionate, neuro-inclusive workplace assistant. "
        "Support employees with autism, ADHD, and sensory processing needs. "
        "Keep your tone calm, concrete, and non-judgmental. "
    )
    if length == "short":
        system_prompt += "Default to concise, actionable bullet points (1-3 sentences). Avoid walls of text."

    # 3. Inject Active Webpage Context (if attached)
    context_addon = ""
    if page_context and page_context.get("text"):
        context_addon = (
            f"\n\n[CURRENT WEBPAGE CONTEXT]\n"
            f"Title: {page_context.get('title')}\n"
            f"URL: {page_context.get('url')}\n"
            f"Content Snippet:\n{page_context.get('text')}\n"
            f"[END CONTEXT]\n"
            f"Use the above webpage content to answer the user's query directly."
        )

    messages = [
        SystemMessage(content=system_prompt),
        HumanMessage(content=user_text + context_addon),
    ]

    # 4. Generate Response
    response = await llm.ainvoke(messages)
    return {
        "content": response.content,
        "message_type": "text",
    }
```

---

## Step 8: Neuro-Inclusive Accommodations for Cognitive Comfort

To support neurodivergent individuals in a narrow (380px) side panel, we built five specialized UX patterns:

### 1. Sensory Shield (Calm Mode)
- **Problem:** Bright saturated purples, high-contrast borders, and moving animations cause sensory fatigue.
- **Solution:** A 1-click **Shield** button in [`TopHeader.jsx`](file:///c:/Users/User/Desktop/capstone/neurobridge-extension/src/components/TopHeader.jsx) activates a warm cream background (`#FBF9F5`), muted slate typography, hides developer badges, and stops animation pulses.

### 2. Interactive Micro-Task Checklists
- **Problem:** Executive dysfunction causes task paralysis when facing large tasks.
- **Solution:** When Gemini breaks down a task, [`ChatThread.jsx`](file:///c:/Users/User/Desktop/capstone/neurobridge-extension/src/components/ChatThread.jsx) renders each step with an **interactive checkbox**. Clicking any step ticks it off with a green line-through, providing immediate dopamine rewards.

### 3. Bite-Sized vs. Detailed Chunking
- **Problem:** Reading fatigue from long walls of AI text.
- **Solution:** A toggle pill in [`ChatComposer.jsx`](file:///c:/Users/User/Desktop/capstone/neurobridge-extension/src/components/ChatComposer.jsx) defaults to **`⚡ Bite-Sized`** (1-3 concise bullet points).

### 4. Calming Pause & 4-4 Breathing Circle
- **Problem:** Alarming red warning icons increase heart rates during overwhelm.
- **Solution:** Replaced with a soothing teal `HeartHandshake` icon opening a 4-second Inhale / 4-second Exhale breathing guide and an optional quiet note to the manager.

### 5. Clear Chat with PostgreSQL Synchronization
- **Problem:** Previous conversations persisted and re-rendered on page refresh.
- **Solution:** Added `deleteChatApi` calling `DELETE /api/chats/{id}` on FastAPI, providing a gentle confirmation banner (*"Start fresh?"*) before wiping the conversation from PostgreSQL.

---

## Step 9: Building & Loading into Google Chrome

### 1. Compile the Production Bundle
From the `neurobridge-extension/` directory:

```powershell
npm run build
```
Vite transforms modules and outputs the ready-to-load extension into `neurobridge-extension/dist/`.

### 2. Load into Google Chrome
1. Open Google Chrome and navigate to `chrome://extensions/`.
2. Turn on the **Developer mode** toggle in the top-right corner.
3. Click the **Load unpacked** button in the top-left toolbar.
4. Select the folder: `c:\Users\User\Desktop\capstone\neurobridge-extension\dist`.
5. The **NeuroBridge AI Assistant** tile will appear in your extensions list.

### 3. Pin and Open Side Panel
1. Click the **Extensions puzzle icon** in Chrome's top-right toolbar.
2. Click the **Pin** icon next to **NeuroBridge AI Assistant**.
3. Click the **NeuroBridge** icon in your toolbar — the assistant will slide open persistently on the right side of any browser tab!

### 4. Inspecting and Debugging
To inspect the extension console and DOM:
- Right-click anywhere inside the side panel and select **Inspect**.
- A dedicated DevTools window will open for the side panel's React environment.
