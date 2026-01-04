---
theme: seriph
background: 
title: Developing Extensions with Frontend Frameworks
info: |
  ## Browser Extension Development
  Building modern browser extensions using frontend frameworks
class: text-center hero-slide
drawings:
  persist: false
transition: fade-out
mdc: true
colorSchema: dark
lineNumbers: true
---

<div class="hero-orb hero-orb-left"></div>
<div class="hero-orb hero-orb-right"></div>

<div class="hero-stack">
  <h1>Developing Extensions</h1>
  <h2>with Frontend Frameworks</h2>
  <p>Building Modern Browser Extensions</p>
  <div v-click class="hero-tags">
    <span class="hero-tag">Manifest V3</span>
    <span class="hero-tag">React + Vue</span>
    <span class="hero-tag">Service Workers</span>
  </div>
</div>

<div class="abs-br m-6 flex gap-2 icon-links">
  <a href="https://github.com" target="_blank" class="text-xl slidev-icon-btn opacity-50 !border-none !hover:text-white">
    <mdi:github />
  </a>
</div>

---
transition: fade-out
layout: intro
class: agenda-slide
---

# Agenda

<div class="grid grid-cols-2 gap-8 mt-8 agenda-grid">
<div
  v-click
  class="agenda-card glass-panel fade-up"
  :class="$clicks < 1 ? 'translate-y-6 opacity-0' : 'translate-y-0 opacity-100'"
>

## Part 1: Extension Basics
- 🧩 Extension Architecture
- 📂 Manifest Configuration
- 🔌 Content Scripts & Background Workers
- 💬 Message Passing

</div>
<div
  v-click="2"
  class="agenda-card glass-panel fade-up"
  style="animation-delay: .08s;"
  :class="$clicks < 2 ? 'translate-y-6 opacity-0' : 'translate-y-0 opacity-100'"
>

## Part 2: Frontend Frameworks
- ⚛️ React in Extensions
- 💚 Vue.js Integration
- 🔷 TypeScript Setup
- 🎨 Styling Solutions

</div>
</div>

---
layout: section
background: https://images.unsplash.com/photo-1618401471353-b98afee0b2eb?w=1920
class: section-break
---

# Part 1
## Extension Architecture


---
layout: default
---

# Main Components of an Extension

The building blocks of every browser extension

<div class="grid grid-cols-2 gap-6 mt-6">

<div
  v-click="1"
  class="component-card reveal-left p-5 rounded-xl bg-gradient-to-br from-amber-900/40 to-amber-600/20 border border-amber-500/30 hover:border-amber-400/50 transition-all duration-300 hover:scale-[1.02]"
  :class="$clicks < 1 ? 'translate-x--10 opacity-0' : 'translate-x-0 opacity-100'"
>
  <div class="flex items-center gap-3 mb-3">
    <div class="p-2 rounded-lg bg-amber-500/20">
      <mdi:file-document-outline class="text-amber-400 text-2xl" />
    </div>
    <h3 class="text-xl font-bold text-amber-300">manifest.json</h3>
  </div>
  <p class="text-sm text-slate-300 leading-relaxed">
    The <strong>configuration file</strong> that defines your extension's metadata, permissions, and entry points.
  </p>
  <div class="mt-3 text-xs text-amber-400/70 flex items-center gap-1">
    <mdi:information-outline /> Required for all extensions
  </div>
</div>

<div
  v-click="2"
  class="component-card reveal-right p-5 rounded-xl bg-gradient-to-br from-purple-900/40 to-purple-600/20 border border-purple-500/30 hover:border-purple-400/50 transition-all duration-300 hover:scale-[1.02]"
  :class="$clicks < 2 ? 'translate-x-10 opacity-0' : 'translate-x-0 opacity-100'"
>
  <div class="flex items-center gap-3 mb-3">
    <div class="p-2 rounded-lg bg-purple-500/20">
      <mdi:application-outline class="text-purple-400 text-2xl" />
    </div>
    <h3 class="text-xl font-bold text-purple-300">popup.html</h3>
  </div>
  <p class="text-sm text-slate-300 leading-relaxed">
    The <strong>popup UI</strong> that appears when clicking the extension icon. Handles user interactions and displays information.
  </p>
  <div class="mt-3 text-xs text-purple-400/70 flex items-center gap-1">
    <mdi:eye-outline /> User-facing interface
  </div>
</div>

<div
  v-click="3"
  class="component-card reveal-left p-5 rounded-xl bg-gradient-to-br from-blue-900/40 to-blue-600/20 border border-blue-500/30 hover:border-blue-400/50 transition-all duration-300 hover:scale-[1.02]"
  :class="$clicks < 3 ? 'translate-x--10 opacity-0' : 'translate-x-0 opacity-100'"
>
  <div class="flex items-center gap-3 mb-3">
    <div class="p-2 rounded-lg bg-blue-500/20">
      <mdi:cog-outline class="text-blue-400 text-2xl" />
    </div>
    <h3 class="text-xl font-bold text-blue-300">background.js</h3>
  </div>
  <p class="text-sm text-slate-300 leading-relaxed">
    The <strong>service worker</strong> that runs in the background. Handles events, and coordinates between components.
  </p>
  <div class="mt-3 text-xs text-blue-400/70 flex items-center gap-1">
    <mdi:timer-outline /> Event-driven, auto-sleeps
  </div>
</div>

<div
  v-click="4"
  class="component-card reveal-right p-5 rounded-xl bg-gradient-to-br from-emerald-900/40 to-emerald-600/20 border border-emerald-500/30 hover:border-emerald-400/50 transition-all duration-300 hover:scale-[1.02]"
  :class="$clicks < 4 ? 'translate-x-10 opacity-0' : 'translate-x-0 opacity-100'"
>
  <div class="flex items-center gap-3 mb-3">
    <div class="p-2 rounded-lg bg-emerald-500/20">
      <mdi:code-tags class="text-emerald-400 text-2xl" />
    </div>
    <h3 class="text-xl font-bold text-emerald-300">content.js</h3>
  </div>
  <div class="flex flex-col justify-between">
  <p class="text-sm text-slate-300 leading-relaxed">
    Injected into <strong>web pages</strong> to interact with DOM elements.
  </p>
  <div class="mt-3 text-xs text-emerald-400/70 flex items-center gap-1">
    <mdi:web /> Interacts with page DOM
  </div>
  </div>
</div>

</div>

<style>
.component-card {
  backdrop-filter: blur(10px);
  box-shadow: 0 4px 20px rgba(0, 0, 0, 0.3);
}
.component-card:hover {
  box-shadow: 0 8px 30px rgba(0, 0, 0, 0.4);
}
</style>

---
transition: slide-up
---


# Browser Extension Architecture

The core components of a modern browser extension

<v-switch>
<template #0>
```mermaid {scale: 0.8}
graph TB
    subgraph Extension["Browser Extension"]
        M[Manifest.json] --> BG[Background Script]
        M --> CS[Content Scripts]
        M --> P[Popup UI]
        M --> O[Options Page]
    end

```
</template>

<template #1>
```mermaid {scale: 0.7}
graph TB
    subgraph Extension["Browser Extension"]
        BG[Background Script]
        CS[Content Scripts]
        P[Popup UI]
        O[Options Page]
        
        BG <--> CS
        BG <--> P
        BG <--> O
    end
    
    subgraph Browser["Browser APIs"]
        T[Tabs API]
        S[Storage API]
        R[Runtime API]
    end
    
    BG --> T
    BG --> S
    BG --> R
```
</template>
</v-switch>

<style>
.slidev-layout {
  background: linear-gradient(135deg, #1a1a2e 0%, #16213e 100%);
}
</style>

---
layout: default
layoutClass: gap-8
---

<div class="absolute right-16 top-24 z-10 max-w-md p-6 glass-panel rounded-xl shadow-2xl border border-white/10 text-right">
  <h1 class="text-4xl font-bold mb-2 !border-none">Manifest V3</h1>
  <p class="text-lg opacity-80">The configuration heart of your extension</p>
</div>

<div class="code-scroll code-panel glass-panel panel-animate">

```json {all|2|3-8|9-20|21-24|all}
{
  "manifest_version": 3,
  "name": "My Extension",
  "version": "1.0.0",
  "description": "A modern extension",
  "icons": {
    "128": "icon.png"
  },
  "action": {
    "default_popup": "popup.html",
    "default_icon": "icon.png"
  },
  "background": {
    "service_worker": "background.js",
    "type": "module"
  },
  "content_scripts": [{
    "matches": ["<all_urls>"],
    "js": ["content.js"]
  }],
  "permissions": [
    "storage",
    "activeTab"
  ]
}

```
</div>

<style>
  .col-left{
  font-size: 10px;
}
.code-scroll :deep(.slidev-code){
  max-height: 900px;
  overflow-y: visible !important;
}
</style>

---
layout: default
---
# Manifest V2 vs V3

<table class="w-full data-table panel-animate">
  <thead>
    <tr>
      <th>Area</th>
      <th>Manifest V2</th>
      <th>Manifest V3</th>
    </tr>
  </thead>
  <tbody>
    <tr v-click>
      <td><strong>Background Logic</strong></td>
      <td>Persistent background pages (always running)</td>
      <td><strong>Service Workers</strong> (event-based, auto-sleep)</td>
    </tr>
    <tr v-click>
      <td><strong>Performance</strong></td>
      <td>Higher memory usage</td>
      <td><strong>Lower memory, better efficiency</strong></td>
    </tr>
    <tr v-click>
      <td><strong>Security Model</strong></td>
      <td>Less restrictive</td>
      <td><strong>Much stricter</strong></td>
    </tr>
    <tr v-click>
      <td><strong>Network Requests</strong></td>
      <td><code>webRequest</code> with full blocking</td>
      <td><strong><code>declarativeNetRequest</code> only</strong></td>
    </tr>
    <tr class="opacity-0">
      <td><strong>Remote Code</strong></td>
      <td>Allowed</td>
      <td><strong>Disallowed</strong></td>
    </tr>
    <tr class="opacity-0">
      <td><strong>Execution Model</strong></td>
      <td>Long-lived JS context</td>
      <td><strong>Short-lived, stateless</strong></td>
    </tr>
    <tr class="opacity-0">
      <td><strong>Promises</strong></td>
      <td>Mostly callbacks</td>
      <td><strong>Native Promises supported</strong></td>
    </tr>
    <tr class="opacity-0">
      <td><strong>DOM Access</strong></td>
      <td>Possible in background pages</td>
      <td><strong>No DOM in service workers</strong></td>
    </tr>
    <tr class="opacity-0">
      <td><strong>Chrome Support</strong></td>
      <td>Deprecated</td>
      <td><strong>Required</strong></td>
    </tr>
  </tbody>
</table>

<style>
table {
  border-collapse: collapse;
  font-size: 1rem;
}
table, th, td {
  border: 1px solid #2f5579ff;
}
th, td {
  padding: 8px;
  text-align: left;
}
th {
  background-color: #2f5579ff;
}
</style>


<style>
table {
  border-collapse: collapse;
  font-size: 1rem;
}
table, th, td {
  border: 1px solid #2f5579ff;
}
th, td {
  padding: 8px;
  text-align: left;
}
th {
  background-color: #2f5579ff;
}
</style>

---
layout: two-cols
layoutClass: gap-4
transition: slide-right
---

## Network Request Handling

<v-click>
```javascript
// Manifest V2 Background
chrome.webRequest
  .onBeforeRequest.addListener(
  function(details) {
    if (details.url.includes("ads")) {
      return { cancel: true };
    }
  },
  { urls: ["<all_urls>"] },
  ["blocking"]
);
```
</v-click>
::right::

<div class="code-xs glass-panel code-panel panel-animate">
<v-click>
```json
// manifest.json
{
  "manifest_version": 3,
  "permissions": ["declarativeNetRequest"],
  "declarative_net_request": {
    "rule_resources": [
      {
        "id": "ruleset_1",
        "enabled": true,
        "path": "rules.json"
      }
    ]
  }
}
```

```json
// rules.json
[
  {
    "id": 1,
    "priority": 1,
    "action": { "type": "block" },
    "condition": {
      "urlFilter": "ads",
      "resourceTypes": 
        ["script", "image"]
    }
  }
]
```
</v-click>

</div>

<style>
.code-xs {
  font-size: 0.7rem;
}
.slidev-code {
  font-size: 0.6rem !important;
  line-height: 1rem !important;
}
</style>

---
layout: default
transition: slide-up
---

# Manifest V2 vs V3

<table class="w-full data-table panel-animate">
  <thead>
    <tr>
      <th>Area</th>
      <th>Manifest V2</th>
      <th>Manifest V3</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><strong>Background Logic</strong></td>
      <td>Persistent background pages (always running)</td>
      <td><strong>Service Workers</strong> (event-based, auto-sleep)</td>
    </tr>
    <tr>
      <td><strong>Performance</strong></td>
      <td>Higher memory usage</td>
      <td><strong>Lower memory, better efficiency</strong></td>
    </tr>
    <tr>
      <td><strong>Security Model</strong></td>
      <td>Less restrictive</td>
      <td><strong>Much stricter</strong></td>
    </tr>
    <tr>
      <td><strong>Network Requests</strong></td>
      <td><code>webRequest</code> with full blocking</td>
      <td><strong><code>declarativeNetRequest</code> only</strong></td>
    </tr>
    <tr v-click>
      <td><strong>Remote Code</strong></td>
      <td>Allowed</td>
      <td><strong>Disallowed</strong></td>
    </tr>
    <tr v-click>
      <td><strong>Execution Model</strong></td>
      <td>Long-lived JS context</td>
      <td><strong>Short-lived, stateless</strong></td>
    </tr>
    <tr v-click>
      <td><strong>Promises</strong></td>
      <td>Mostly callbacks</td>
      <td><strong>Native Promises supported</strong></td>
    </tr>
    <tr v-click>
      <td><strong>DOM Access</strong></td>
      <td>Possible in background pages</td>
      <td><strong>No DOM in service workers</strong></td>
    </tr>
    <tr v-click>
      <td><strong>Chrome Support</strong></td>
      <td>Deprecated</td>
      <td><strong>Required</strong></td>
    </tr>
  </tbody>
</table>

<style>
table {
  border-collapse: collapse;
  font-size: 1rem;
}
table, th, td {
  border: 1px solid #2f5579ff;
}
th, td {
  padding: 8px;
  text-align: left;
}
th {
  background-color: #2f5579ff;
}
</style>



---

# Content Scripts

Injecting code into web pages

<div class="grid grid-cols-2 gap-8 contentoie">
<div>

```js {all|1-4|6-10|12-19}
// content.js
// Runs in the context of web pages

console.log('Content script loaded!');

// Access and modify the DOM
const highlightElements = () => {
  document.querySelector('h1')
    .style.backgroundColor = 'rgba(255, 255, 0, 0.3)';
};

// Listen for messages from background
chrome.runtime.onMessage.addListener(
  (message, _, sendResponse) => {
    if (message.action === 'highlight') {
      highlightElements();
      sendResponse({ success: true });
    }
  }
);
```

</div>

</div>


---
transition: slide-up
---

<div>

## Isolation Contexts

```mermaid {scale: 0.65}
graph TD
    subgraph WP["Web Page Context"]
        DOM[DOM Elements]
        WJS[Page JavaScript]
    end
    
    subgraph CS["Content Script Context"]
        CJS[Your Script]
        CAPI[Limited APIs]
    end
    
    subgraph EXT["Extension Context"]
        BG[Background]
        FULL[Full APIs]
    end
    
    CJS --> DOM
    CJS -.->|"Isolated"| WJS
    CJS <--> BG
```

<v-click>

<div class="mt-4 p-3 bg-blue-500/20 rounded border border-blue-500/50">
💡 Content scripts share DOM but have isolated JavaScript scope
</div>

</v-click>

</div>


---
transition: slide-up
---

# Background Service Workers

The central hub of your extension

```ts {all|1-5|7-15|all}
// background.js (Service Worker)
chrome.runtime.onInstalled.addListener(() => {
  console.log('Extension installed!');
  chrome.storage.local.set({ enabled: true });
});

// Handle messages from popup or content scripts
chrome.runtime.onMessage.addListener(
  (message, sender, sendResponse) => {
    switch (message.action) {
      case 'captureTab':
        handleCapture(sendResponse);
        return true; 
    }
});

```

<div class="absolute bottom-12 right-12">

<v-click>

```mermaid 
stateDiagram-v2
    [*] --> Idle
    Idle --> Active: Event
    Active --> Processing: Handle
    Processing --> Idle: Complete
    Idle --> [*]: Timeout
```

</v-click>

</div>

---
transition: slide-up
---

# Message Passing

Communication between extension components

<v-switch >
<template #0>
<div class="grid grid-cols-3 gap-4 mt-4">

<div
  class="fade-up p-4 bg-gradient-to-br from-purple-900/50 to-purple-600/30 rounded-xl border border-purple-500/30"
  style="animation-delay: 0.05s;"
>

### Popup → Background

```ts
// In popup.js
chrome.runtime.sendMessage({
  action: 'doSomething',
  data: { key: 'value' }
}, (response) => {
  console.log(response);
});
```

</div>

<div
  class="fade-up p-4 bg-gradient-to-br from-blue-900/50 to-blue-600/30 rounded-xl border border-blue-500/30"
  style="animation-delay: 0.15s;"
>

### Background → Content

```ts
// In background.js
chrome.tabs.sendMessage(
  tabId,
  { action: 'highlight' },
  (response) => {
    console.log(response);
  }
);
```

</div>

<div
  class="fade-up p-4 bg-gradient-to-br from-green-900/50 to-green-600/30 rounded-xl border border-green-500/30"
  style="animation-delay: 0.25s;"
>

### Long-lived Connections

```ts
// Port-based messaging
const port = chrome.runtime
  .connect({ name: 'main' });
  
port.onMessage.addListener(
  (msg) => handleMessage(msg)
);

port.postMessage({ 
  action: 'subscribe' 
});
```

</div>

</div>
</template>
<template #1>
<div v-click class="mt-6">

```mermaid {scale: 0.6}
sequenceDiagram
    participant P as Popup
    participant B as Background
    participant C as Content Script
    
    P->>B: sendMessage()
    B->>C: tabs.sendMessage()
    C-->>B: Response
    B-->>P: Callback
```

</div></template>
</v-switch>
---
layout: section
background: https://images.unsplash.com/photo-1633356122544-f134324a6cee?w=1920
class: section-break
---

# Part 2
## Integrating Frontend Frameworks

---

# Why Use Frontend Frameworks?

Benefits for extension development

<div class="grid grid-cols-2 gap-12 mt-8">

<div>

## Challenges Without Frameworks

<v-clicks>

- 🔄 Manual DOM manipulation
- 📊 Complex state management
- 🧩 No component reusability  
- 🐛 Harder debugging

</v-clicks>

</div>

<div>

## Benefits With Frameworks

<div class="space-y-3">
<v-clicks>

<div class="reveal-up p-3 bg-green-500/20 rounded-lg border border-green-500/50 flex items-center gap-3">
  <mdi:check-circle class="text-green-400 text-xl" />
  <span>Reactive state management</span>
</div>

<div class="reveal-up p-3 bg-green-500/20 rounded-lg border border-green-500/50 flex items-center gap-3">
  <mdi:check-circle class="text-green-400 text-xl" />
  <span>Component-based architecture</span>
</div>

<div class="reveal-up p-3 bg-green-500/20 animate-pulse rounded-lg border border-green-500/50 flex items-center gap-3">
  <mdi:check-circle class="text-green-400 text-xl" />
  <span>Hot Module Replacement</span>
</div>

<div class="reveal-up p-3 bg-green-500/20 rounded-lg border border-green-500/50 flex items-center gap-3">
  <mdi:check-circle class="text-green-400 text-xl" />
  <span>TypeScript integration</span>
</div>

<div class="reveal-up p-3 bg-green-500/20 rounded-lg border border-green-500/50 flex items-center gap-3">
  <mdi:check-circle class="text-green-400 text-xl" />
  <span>Rich ecosystem & tooling</span>
</div>

</v-clicks>
</div>

</div>
</div>

---
layout: two-cols
layoutClass: gap-8
---

# Project Structure

Organizing a framework-based extension

```bash {all|2-5|6-9|10-12|13-16|17-18|19-20}
my-extension/
├── src/
│   ├── popup/
│   │   ├── App.tsx
│   │   └── main.tsx
│   ├── content/
│   │   └── index.ts
│   ├── background/
│   │   └── index.ts
│   ├── options/
│   │   ├── App.tsx
│   │   └── main.tsx
│   └── shared/
│       ├── hooks/
│       ├── utils/
│       └── types/
├── public/
│   └── manifest.json
├── vite.config.ts
└── package.json
```

::right::

<div class="mt-10">

<!-- ## Entry Points

<v-switch transition="fade" mode="out-in">

<template #1>

**Popup** - Main extension UI
- Shown when clicking the icon
- Limited to 800x600px
- Closes when focus is lost

</template>

<template #2>

**Content** - Page injection
- Runs within web pages
- Can modify page DOM
- Isolated JavaScript context

</template>

<template #3>

**Background** - Service worker
- No DOM access
- Handles events & APIs
- Manages extension state

</template>

<template #4>

**Options** - Settings page
- Full-page settings UI
- Persistent navigation

</template>

</v-switch> -->

</div>

---
layout: default
transition: fade-out
clicks: 2
---


<HeroSelector />

---
layout: default
transition: fade-out
clicks: 1
---


<HeroSelector :start-index="2" :direction="-1" :max-moves="1" />

---

# Vite Configuration for Extensions

Setting up the build system

```ts
// vite.config.ts
import { defineConfig } from 'vite';
import react from '@vitejs/plugin-react';
import { resolve } from 'path';

export default defineConfig({
  plugins: [react()],
  
  build: {
    rollupOptions: {
      input: {
        popup: resolve(__dirname, 'popup.html'),
        options: resolve(__dirname, 'options.html'),
        content: resolve(__dirname, 'src/content/main.tsx'),
        background: resolve(__dirname, 'src/background/index.ts'),
      },
      output: {
        entryFileNames: (chunk) => {
          if (chunk.name === 'content' || chunk.name === 'background') {
            return '[name].js';
          }
          return 'assets/[name]-[hash].js';
        },
      },
    },
    outDir: 'dist',
    emptyDirFirst: true,
  },
  
  // HMR for development
  server: {
    port: 5173,
    hmr: {
      host: 'localhost',
    },
  },
});
```


---

# Parcel Configuration

Zero-config approach using manifest as entry point

````md magic-move {lines: true}

```json 
// package.json
{
  "scripts": {
    "start": "parcel watch src/manifest.json",
    "build": "parcel build src/manifest.json"
  },
  "dependencies": {
    "react": "^18.3.1",
    "react-dom": "^18.3.1"
  },
  "devDependencies": {
    "@parcel/config-webextension": "^2.12.0",
    "parcel": "^2.12.0"
  }
}
```

```json 
// package.json
{
  "scripts": {
    "start": "parcel watch src/manifest.json --config @parcel/config-webextension",
    "build": "parcel build src/manifest.json --config @parcel/config-webextension"
  },
  "dependencies": {
    "react": "^18.3.1",
    "react-dom": "^18.3.1"
  },
  "devDependencies": {
    "@parcel/config-webextension": "^2.12.0",
    "parcel": "^2.12.0"
  }
}
```

```json 
// package.json
{
  "scripts": {
    "start": "parcel watch src/manifest.json --config @parcel/config-webextension",
    "build": "parcel build src/manifest.json --config @parcel/config-webextension --no-source-maps"
  },
  "dependencies": {
    "react": "^18.3.1",
    "react-dom": "^18.3.1"
  },
  "devDependencies": {
    "@parcel/config-webextension": "^2.12.0",
    "parcel": "^2.12.0"
  }
}
```

````
<!-- <div v-click class="absolute right-5 bottom-5 w-42">
  <img src="https://media3.giphy.com/media/v1.Y2lkPTc5MGI3NjExcXl1OWtrMWRlMjFxc2NsOWhodDhicXNlNWNzMWt0azFxeDJkN3NrMCZlcD12MV9pbnRlcm5hbF9naWZfYnlfaWQmY3Q9Zw/cJMlR1SsCSkUjVY3iK/giphy.gif" />

<p class="absolute top-0 text-center w-full font-bold text-2xl text-white">Apple</p>
</div> -->

<div class="absolute bottom-4 left-4 right-4 p-3 bg-purple-500/10 rounded-lg border border-purple-500/30 text-sm">
💡 Parcel automatically resolves imported React files from the manifest entry points.
</div>

<style>
.slidev-code {
  font-size: 0.75rem;
  line-height: 1.2;
}
</style>
---
clicks: 3
---

# React Framework

Focus on the React stack before diving into code.

<HeroSelector
  :heroes="[
    {
      name: 'React',
      tagline: 'Hooks + JSX',
      accent: '#61dafb',
      glow: 'rgba(97, 218, 251, 0.45)',
      gradient: 'linear-gradient(140deg, rgba(20, 42, 58, 0.95), rgba(10, 12, 18, 0.95))',
      icon: 'i-logos:react',
    },
    {
      name: 'Vue',
      tagline: 'Progressive core',
      accent: '#42b883',
      glow: 'rgba(66, 184, 131, 0.4)',
      gradient: 'linear-gradient(140deg, rgba(18, 48, 34, 0.95), rgba(10, 12, 18, 0.95))',
      icon: 'i-logos:vue',
    },
    {
      name: 'Svelte',
      tagline: 'Compile-time magic',
      accent: '#ff3e00',
      glow: 'rgba(255, 62, 0, 0.4)',
      gradient: 'linear-gradient(140deg, rgba(58, 20, 12, 0.95), rgba(10, 12, 18, 0.95))',
      icon: 'i-logos:svelte-icon',
    },
  ]"
  :start-index="0"
  :max-moves="3"
/>

---

# React Extension Popup

Building an interactive popup UI

````md magic-move {lines: true}
```tsx
// src/popup/App.tsx - Basic structure

export default function App() {
  return (
    <div className="popup-container">
      <h1>My Extension</h1>
      <p>Status: Whatever</p>
    </div>
  );
}
```

```tsx
// src/popup/App.tsx - Basic structure

export default function App() {
  return (
    <div className="text-center text-slate-800 p-4 rounded-3xl flex flex-col gap-5 border border-slate-200 shadow-lg">
      <h1>My Extension</h1>
      <p>Status: Whatever</p>
    </div>
  );
}
```
```tsx 
// src/popup/App.tsx - With state
import { useState } from 'react';

export default function App() {
  const [enabled, setEnabled] = useState(false);

  const handleToggle = () => {
      const newValue = !enabled;
      setEnabled(newValue);
    };


  return (
    <div className="text-center text-slate-800 p-4 rounded-3xl flex flex-col gap-5 border border-slate-200 shadow-lg">
      <h1>My Extension</h1>
      <button onClick={handleToggle}>
        {enabled ? 'Disable' : 'Enable'}
      </button>
    </div>
  );
}
```

```tsx 
// src/popup/App.tsx - With state
import { useState } from 'react';

export default function App() {
  const [enabled, setEnabled] = useState(false);
  
  const handleToggle = () => {
      const newValue = !enabled;
      setEnabled(newValue);
      chrome.runtime.sendMessage({ action: 'setEnabled', enabled: newValue });
  };

  return (
    <div className="text-center text-slate-800 p-4 rounded-3xl flex flex-col gap-5 border border-slate-200 shadow-lg">
      <h1>My Extension</h1>
      <button onClick={handleToggle}>
        {enabled ? 'Disable' : 'Enable'}
      </button>
    </div>
  );
}
```

```tsx 
// src/popup/App.tsx - With state
import { useState, useEffect } from 'react';

export default function App() {
  const [enabled, setEnabled] = useState(false);
  
  const handleToggle = () => {
      const newValue = !enabled;
      setEnabled(newValue);
      chrome.runtime.sendMessage({ action: 'setEnabled', enabled: newValue });
      chrome.storage.local.set({ enabled: newValue });
    };

  useEffect(() => {
    chrome.storage.local.get(['enabled'], (result) => {
      setEnabled(result.enabled ?? false);
    });
  }, []);


  return (
    <div className="text-center text-slate-800 p-4 rounded-3xl flex flex-col gap-5 border border-slate-200 shadow-lg">
      <h1>My Extension</h1>
      <button onClick={handleToggle}>
        {enabled ? 'Disable' : 'Enable'}
      </button>
    </div>
  );
}
```
````

---
clicks: 1
---

# Vue Framework

Focus on the Vue stack before diving into code.

<HeroSelector
  :heroes="[
    {
      name: 'React',
      tagline: 'Hooks + JSX',
      accent: '#61dafb',
      glow: 'rgba(97, 218, 251, 0.45)',
      gradient: 'linear-gradient(140deg, rgba(20, 42, 58, 0.95), rgba(10, 12, 18, 0.95))',
      icon: 'i-logos:react',
    },
    {
      name: 'Vue',
      tagline: 'Progressive core',
      accent: '#42b883',
      glow: 'rgba(66, 184, 131, 0.4)',
      gradient: 'linear-gradient(140deg, rgba(18, 48, 34, 0.95), rgba(10, 12, 18, 0.95))',
      icon: 'i-logos:vue',
    },
    {
      name: 'Svelte',
      tagline: 'Compile-time magic',
      accent: '#ff3e00',
      glow: 'rgba(255, 62, 0, 0.4)',
      gradient: 'linear-gradient(140deg, rgba(58, 20, 12, 0.95), rgba(10, 12, 18, 0.95))',
      icon: 'i-logos:svelte-icon',
    },
  ]"
  :start-index="0"
  :max-moves="1"
/>

---

# Vue.js Extension Popup

Alternative framework approach

````md magic-move {lines: true}


```vue 
<!-- src/popup/App.vue -->
<template>
  <div class="text-center text-slate-800 p-4 rounded-3xl flex flex-col gap-5 border border-slate-200 shadow-lg">
    <h1>{{ title }}</h1>
    
    <div class="bg-slate-200 p-2 rounded-2xl border border-slate-200">
      <span :class="statusClass">
        {{ enabled ? 'Active' : 'Inactive' }}
      </span>
    </div>
    
    <button @click="handleToggle" class="bg-slate-200 p-2 rounded-2xl border border-slate-200">
      {{ enabled ? 'Disable' : 'Enable' }}
    </button>
  </div>
</template>

<script setup lang="ts">
import { ref, computed, onMounted } from 'vue';

const title = 'My Extension';
const enabled = ref(false);

const statusClass = computed(() => ({
  'status-active': enabled.value,
  'status-inactive': !enabled.value,
}));

onMounted(async () => {
  const result = await chrome.storage.local.get(['enabled']);
  enabled.value = result.enabled ?? false;
});

const handleToggle = async () => {
  enabled.value = !enabled.value;
  await chrome.storage.local.set({ enabled: enabled.value });
  chrome.runtime.sendMessage({ 
    action: 'toggle', 
    enabled: enabled.value 
  });
};
</script>
```


```vue 
<!-- src/popup/App.vue -->
<template>
  <div class="popup-container">
    <h1>{{ title }}</h1>
    
    <div class="status-card">
      <span :class="statusClass">
        {{ enabled ? 'Active' : 'Inactive' }}
      </span>
    </div>
    
    <button @click="handleToggle" class="toggle-btn">
      {{ enabled ? 'Disable' : 'Enable' }}
    </button>
  </div>
</template>

<script setup lang="ts">
import { ref, computed, onMounted } from 'vue';

const title = 'My Extension';
const enabled = ref(false);

const statusClass = computed(() => ({
  'status-active': enabled.value,
  'status-inactive': !enabled.value,
}));

onMounted(async () => {
  const result = await chrome.storage.local.get(['enabled']);
  enabled.value = result.enabled ?? false;
});

const handleToggle = async () => {
  enabled.value = !enabled.value;
  await chrome.storage.local.set({ enabled: enabled.value });
  chrome.runtime.sendMessage({ 
    action: 'toggle', 
    enabled: enabled.value 
  });
};
</script>
```
```vue 
<!-- src/popup/App.vue -->
<template>
  <div class="text-center text-slate-800 p-4 rounded-3xl flex flex-col gap-5 border border-slate-200 shadow-lg">
    <h1>{{ title }}</h1>
    
    <div class="bg-slate-200 p-2 rounded-2xl border border-slate-200">
      <span :class="statusClass">
        {{ enabled ? 'Active' : 'Inactive' }}
      </span>
    </div>
    
    <button @click="handleToggle" class="bg-slate-200 p-2 rounded-2xl border border-slate-200">
      {{ enabled ? 'Disable' : 'Enable' }}
    </button>
  </div>
</template>

<script setup lang="ts">
import { ref, computed, onMounted } from 'vue';

const title = 'My Extension';
const enabled = ref(false);

const statusClass = computed(() => ({
  'status-active': enabled.value,
  'status-inactive': !enabled.value,
}));

onMounted(async () => {
  const result = await chrome.storage.local.get(['enabled']);
  enabled.value = result.enabled ?? false;
});

const handleToggle = async () => {
  enabled.value = !enabled.value;
  await chrome.storage.local.set({ enabled: enabled.value });
  chrome.runtime.sendMessage({ 
    action: 'toggle', 
    enabled: enabled.value 
  });
};
</script>
```
````

---

# TypeScript for Extensions

Type-safe extension development


```ts 
// src/shared/types/messages.ts

export interface MessageBase {
  action: string;
}

export interface CaptureMessage extends MessageBase {
  action: 'capture';
  format: 'png' | 'jpeg' | 'webp';
  quality: number;
}

export type ExtensionMessage = Whatever | CaptureMessage;

// Type-safe message sender
export const sendMessage = <T extends ExtensionMessage>(
  message: T
): Promise<unknown> => {
  return chrome.runtime.sendMessage(message);
};
```


<style scoped>
.slidev-code {
  font-size:.75rem !important;
  line-height: 1.2 !important;
}
</style>
---

# Custom Hooks for Extensions

Reusable logic patterns

<div class="whatt">

````md magic-move {lines:true}

```tsx
// src/shared/hooks/useStorage.ts
import { useState, useEffect, useCallback } from 'react';

export function useStorage<T>(key: string, defaultValue: T) {
  const [value, setValue] = useState<T>(defaultValue);
  const [loading, setLoading] = useState(true);

}
```

```tsx
// src/shared/hooks/useStorage.ts
import { useState, useEffect, useCallback } from 'react';

export function useStorage<T>(key: string, defaultValue: T) {
  const [value, setValue] = useState<T>(defaultValue);
  const [loading, setLoading] = useState(true);

  useEffect(() => {
    chrome.storage.local.get([key]).then((result) => {
      if (result[key] !== undefined) {
        setValue(result[key]);
      }
      setLoading(false);
    });
  }, [key]);

}
```


```tsx
// src/shared/hooks/useStorage.ts
import { useState, useEffect, useCallback } from 'react';

export function useStorage<T>(key: string, defaultValue: T) {
  const [value, setValue] = useState<T>(defaultValue);
  const [loading, setLoading] = useState(true);

  useEffect(() => {
    chrome.storage.local.get([key]).then((result) => {
      if (result[key] !== undefined) {
        setValue(result[key]);
      }
      setLoading(false);
    });
  }, [key]);

  const updateValue = useCallback(async (newValue: T) => {
    await chrome.storage.local.set({ [key]: newValue });
    setValue(newValue);
  }, [key]);

}
```

```tsx
// src/shared/hooks/useStorage.ts
import { useState, useEffect, useCallback } from 'react';

export function useStorage<T>(key: string, defaultValue: T) {
  const [value, setValue] = useState<T>(defaultValue);
  const [loading, setLoading] = useState(true);

  useEffect(() => {
    chrome.storage.local.get([key]).then((result) => {
      if (result[key] !== undefined) {
        setValue(result[key]);
      }
      setLoading(false);
    });
  }, [key]);

  const updateValue = useCallback(async (newValue: T) => {
    await chrome.storage.local.set({ [key]: newValue });
    setValue(newValue);
  }, [key]);

  return [value, updateValue, loading] as const;
}
```


```tsx
// src/shared/hooks/useActiveTab.ts
import { useState, useEffect } from 'react';

export function useActiveTab() {
  const [tab, setTab] = useState<chrome.tabs.Tab | null>(null);

  useEffect(() => {
    const getActiveTab = async () => {
      const [activeTab] = await chrome.tabs.query({
        active: true,
        currentWindow: true,
      });
      setTab(activeTab || null);
    };

    getActiveTab();
    
    // Listen for tab changes
    chrome.tabs.onActivated.addListener(getActiveTab);
    return () => {
      chrome.tabs.onActivated.removeListener(getActiveTab);
    };
  }, []);

  return tab;
}
```
````

</div>

<style scoped>
.whatt :deep(.slidev-code), 
.whatt :deep(.shiki-magic-move-container) {
  font-size: 0.75rem !important;
  line-height: 1.2 !important;
  max-height: 400px;
  overflow: hidden;
}
</style>

---
clicks: 3
---
# Styling Solutions

Modern CSS approaches for extensions

<div class="style-showcase">
  <v-switch :value="$clicks">
    <template #1>
      <div class="style-card full">
      
### CSS Modules

```tsx
import styles from './Button.module.css';

function Button({ children }) {
  return (
    <button className={styles.button}>
      {children}
    </button>
  );
}
```

```css
/* Button.module.css */
.button {
  padding: 8px 16px;
  background: #3b82f6;
  border-radius: 6px;
}
```

<div class="mt-3 text-sm text-green-400">
✓ Scoped styles<br>
✓ No runtime overhead
</div>
      </div>
    </template>
    <template #2>
      <div class="style-card full">
      
### Tailwind CSS

```tsx
function Button({ children }) {
  return (
    <button className="
      px-4 py-2 
      bg-blue-500 
      hover:bg-blue-600
      rounded-md 
      text-white
      transition-colors
    ">
      {children}
    </button>
  );
}
```

<div class="mt-3 text-sm text-green-400">
✓ Utility-first<br>
✓ Great DX
</div>
      </div>
    </template>
    <template #3>
      <div class="style-card full">
      
### CSS-in-JS

```tsx
import styled from 'styled-components';

const Button = styled.button`
  padding: 8px 16px;
  background: #3b82f6;
  border-radius: 6px;
  
  &:hover {
    background: #2563eb;
  }
`;

function App() {
  return <Button>Click me</Button>;
}
```

<div class="mt-3 text-sm text-yellow-400">
⚠ Larger bundle size
</div>
      </div>
    </template>
  </v-switch>

  <div class="style-minis">
    <div class="style-mini" :class="{ show: $clicks >= 1 }">CSS Modules</div>
    <div class="style-mini" :class="{ show: $clicks >= 2 }">Tailwind CSS</div>
    <div class="style-mini" :class="{ show: $clicks >= 3 }">CSS-in-JS</div>
  </div>
</div>

<style scoped>
.style-showcase {
  position: relative;
  margin-top: 1.5rem;
  height: 70vh;
  min-height: 460px;
}

.style-card {
  width: min(100%, 900px);
  padding: 1rem 1.2rem;
  border-radius: 16px;
  border: 1px solid rgba(255, 255, 255, 0.1);
  background: rgba(255, 255, 255, 0.06);
  box-shadow: 0 18px 40px rgba(0, 0, 0, 0.35);
}

.style-minis {
  position: absolute;
  top: 72px;
  right: 24px;
  display: flex;
  flex-direction: column;
  align-items: flex-end;
  gap: 0.6rem;
}

.style-mini {
  padding: 0.45rem 0.85rem;
  border-radius: 999px;
  border: 1px solid rgba(255, 255, 255, 0.14);
  background: rgba(255, 255, 255, 0.06);
  font-size: 0.85rem;
  letter-spacing: 0.01em;
  opacity: 0;
  transform: translateY(12px);
  transition: transform 240ms ease, opacity 240ms ease;
}

.style-mini.show {
  opacity: 0.9;
  transform: translateY(0);
}
</style>

---

# State Management Options

Handling complex extension state


````md magic-move {lines: true}
```ts
// Zustand store for extensions
import { create } from 'zustand';
import { persist } from 'zustand/middleware';

export const useStore = create<ExtensionState>()(
  persist(
    (set) => ({
      enabled: false,
      settings: defaultSettings,
      toggle: () => set(s => ({ enabled: !s.enabled })),
      updateSettings: (updates) => 
        set(s => ({ 
          settings: { ...s.settings, ...updates } 
        })),
    }),
    { name: 'extension-storage' }
  )
);
```

```ts
// Zustand store for extensions
import { create } from 'zustand';
import { persist } from 'zustand/middleware';

export const useStore = create<ExtensionState>()(
  persist(
    (set) => ({}),
    { name: 'extension-storage' }
  )
);
```

```ts
// Zustand store for extensions
import { create } from 'zustand';
import { persist } from 'zustand/middleware';

export const useStore = create<ExtensionState>()(
  persist(
    (set) => ({}),
    {
      name: 'supershot-settings-v2', 
      storage: createJSONStorage(() => chromeStorage),
      partialize: (state) => ({
        settings: state.settings,
        ui: {
          activeTab: state.ui.activeTab,
          showMobileSimulator: state.ui.showMobileSimulator,
          isCapturing: state.ui.isCapturing,
          activeSubTab: state.ui.activeSubTab
        }
      })
    }  )
);
```
````



---


# Publishing Your Extension

Getting your extension to users

<div class="grid grid-cols-2 gap-8 mt-6">

<div>

### Chrome Web Store

<v-clicks>

1. Create a developer account ($5 one-time)
2. Prepare assets:
   - 128x128 icon
   - Screenshots (1280x800)
   - Promotional images
3. Write compelling description
4. Submit for review
5. Wait 3-7 days

</v-clicks>

</div>

<div>

### Other Platforms

<div class="space-y-3">

<div
  v-click="1"
  class="reveal-up p-3 bg-orange-500/20 rounded-lg border border-orange-500/30 flex items-center gap-3"
  :class="$clicks < 1 ? 'translate-y-4 opacity-0' : 'translate-y-0 opacity-100'"
>
  <logos:firefox class="text-2xl text-orange-400" />
  <div>
    <div class="font-semibold">Firefox Add-ons</div>
    <div class="text-sm opacity-70">addons.mozilla.org</div>
  </div>
</div>

<div
  v-click="2"
  class="reveal-up p-3 bg-blue-500/20 rounded-lg border border-blue-500/30 flex items-center gap-3"
  :class="$clicks < 2 ? 'translate-y-4 opacity-0' : 'translate-y-0 opacity-100'"
>
  <logos:microsoft-edge class="text-2xl text-blue-400" />
  <div>
    <div class="font-semibold">Edge Add-ons</div>
    <div class="text-sm opacity-70">microsoftedge.microsoft.com</div>
  </div>
</div>

<div
  v-click="3"
  class="reveal-up p-3 bg-green-500/20 rounded-lg border border-green-500/30 flex items-center gap-3"
  :class="$clicks < 3 ? 'translate-y-4 opacity-0' : 'translate-y-0 opacity-100'"
>
  <mdi:application class="text-2xl text-green-400" />
  <div>
    <div class="font-semibold">Self-Distribution</div>
    <div class="text-sm opacity-70">Enterprise & side-loading</div>
  </div>
</div>

</div>

</div>

</div>

---
layout: center
class: text-center
---

# Summary

<div class="grid grid-cols-2 gap-12 text-left mt-8">

<div
  v-click="1"
  class="reveal-up space-y-4"
  :class="$clicks < 1 ? 'translate-y-6 opacity-0' : 'translate-y-0 opacity-100'"
>

### Extension Fundamentals
- Manifest V3 is the future
- Service workers for background
- Message passing for communication
- Content scripts for page integration

</div>

<div
  v-click="2"
  class="reveal-up space-y-4"
  :class="$clicks < 2 ? 'translate-y-6 opacity-0' : 'translate-y-0 opacity-100'"
>

### Framework Integration
- React/Vue for complex UIs
- TypeScript for type safety
- Vite for fast development
- Custom hooks for reusability

</div>

</div>

<div class="mt-12">

### Resources

[Chrome Extension Docs](https://developer.chrome.com/docs/extensions) · 
[Parcel](https://parceljs.org/recipes/web-extension/) ·
[Chrome Devtools Docs](https://chromedevtools.github.io/devtools-protocol/) 

</div>

---
layout: center
class: text-center
---

# Thank You!

Questions?

<!-- <div class="mt-8 text-lg opacity-70"> -->

<!-- Built with [Slidev](https://sli.dev) -->

<!-- </div> -->

<!-- <PoweredBySlidev class="mt-10" /> -->
