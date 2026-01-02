---
theme: seriph
background: 
title: Developing Extensions with Frontend Frameworks
info: |
  ## Browser Extension Development
  Building modern browser extensions using frontend frameworks
class: text-center
drawings:
  persist: false
transition: slide-left
mdc: true
colorSchema: dark
lineNumbers: true
---

# Developing Extensions 
## with Frontend Frameworks

Building Modern Browser Extensions

<div class="pt-12">
  <span @click="$slidev.nav.next" class="px-2 py-1 rounded cursor-pointer" hover="bg-white bg-opacity-10">
    Press Space to Continue <mdi:arrow-right class="inline"/>
  </span>
</div>

<div class="abs-br m-6 flex gap-2">
  <a href="https://github.com" target="_blank" class="text-xl slidev-icon-btn opacity-50 !border-none !hover:text-white">
    <mdi:github />
  </a>
</div>

---
transition: fade-out
layout: intro
---

# Agenda

<div class="grid grid-cols-2 gap-8 mt-8">
<div>

## Part 1: Extension Basics
- 🧩 Extension Architecture
- 📂 Manifest Configuration
- 🔌 Content Scripts & Background Workers
- 💬 Message Passing

</div>
<div>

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
---

# Part 1
## Extension Architecture Fundamentals


---
layout: default
layoutClass: gap-8
---

# Manifest V3

The configuration heart of your extension

<div class="code-scroll">
```json {all|2|3|4-8|9-20|21-24|all}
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
.code-scroll{
  max-height: 400px;
  overflow-y: scroll;
}
</style>

---
layout: default
---

# Manifest V2 vs V3

<table class="w-full">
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

---
layout: two-cols
layoutClass: gap-4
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

<div class="code-xs">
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
---

# Manifest V2 vs V3

<table class="w-full">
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
transition: slide-up
---


# Browser Extension Architecture

The core components of a modern browser extension

<v-switch>
<template #0>
```mermaid {scale: 0.5}
graph TB
    subgraph Extension["Browser Extension"]
        M[Manifest.json] --> BG[Background Script]
        M --> CS[Content Scripts]
        M --> P[Popup UI]
        M --> O[Options Page]
    end
    
    subgraph Browser["Browser APIs"]
        T[Tabs API]
        S[Storage API]
        R[Runtime API]
    end
```
</template>
<template #1>
```mermaid {scale: 0.5}
graph TB
    subgraph Extension["Browser Extension"]
        M[Manifest.json]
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

# Content Scripts

Injecting code into web pages

<div class="grid grid-cols-2 gap-8 contentoie">
<div>

```js {all|1-4|6-14|16-22}
// content.js
// Runs in the context of web pages

console.log('Content script loaded!');

// Access and modify the DOM
const highlightElements = () => {
  document.querySelectorAll('h1, h2, h3')
    .forEach(el => {
      el.style.backgroundColor = 
        'rgba(255, 255, 0, 0.3)';
    });
};

// Listen for messages from background
chrome.runtime.onMessage.addListener(
  (message, sender, sendResponse) => {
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

# Background Service Workers

The central hub of your extension

```ts {all|1-5|7-15|17-27|all}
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
        return true; // Keep channel open for async
      case 'getData':
        sendResponse(processData(message.data));
    }
});

// React to tab events
chrome.tabs.onUpdated.addListener(
  (tabId, changeInfo, tab) => {
    if (changeInfo.status === 'complete') {
      chrome.tabs.sendMessage(tabId, {
        action: 'pageLoaded',
        url: tab.url
      });
    }
});
```

<div class="absolute bottom-8 right-8">

<v-click>

```mermaid {scale: 0.5}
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

# Message Passing

Communication between extension components

<v-switch >
<template #0>
<div class="grid grid-cols-3 gap-4 mt-4">

<div class="p-4 bg-gradient-to-br from-purple-900/50 to-purple-600/30 rounded-xl border border-purple-500/30">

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

<div class="p-4 bg-gradient-to-br from-blue-900/50 to-blue-600/30 rounded-xl border border-blue-500/30">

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

<div class="p-4 bg-gradient-to-br from-green-900/50 to-green-600/30 rounded-xl border border-green-500/30">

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

<div v-click>

## Benefits With Frameworks

<div class="space-y-3">

<div class="p-3 bg-green-500/20 rounded-lg border border-green-500/50 flex items-center gap-3">
  <mdi:check-circle class="text-green-400 text-xl" />
  <span>Reactive state management</span>
</div>

<div class="p-3 bg-green-500/20 rounded-lg border border-green-500/50 flex items-center gap-3">
  <mdi:check-circle class="text-green-400 text-xl" />
  <span>Component-based architecture</span>
</div>

<div class="p-3 bg-green-500/20 animate-pulse rounded-lg border border-green-500/50 flex items-center gap-3">
  <mdi:check-circle class="text-green-400 text-xl" />
  <span>Hot Module Replacement</span>
</div>

<div class="p-3 bg-green-500/20 rounded-lg border border-green-500/50 flex items-center gap-3">
  <mdi:check-circle class="text-green-400 text-xl" />
  <span>TypeScript integration</span>
</div>

<div class="p-3 bg-green-500/20 rounded-lg border border-green-500/50 flex items-center gap-3">
  <mdi:check-circle class="text-green-400 text-xl" />
  <span>Rich ecosystem & tooling</span>
</div>

</div>

</div>
</div>

---
layout: two-cols
layoutClass: gap-8
---

# Project Structure

Organizing a framework-based extension

```bash {all|2-5|6-9|10-12|13-16|17-18}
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

## Entry Points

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

</v-switch>

</div>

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

# React Extension Popup

Building an interactive popup UI

````md magic-move {lines: true}
```tsx
// src/popup/App.tsx - Basic structure
import { useState } from 'react';

export default function App() {
  return (
    <div className="popup-container">
      <h1>My Extension</h1>
      <p>Status: {enabled ? 'Active' : 'Inactive'}</p>
    </div>
  );
}
```

```tsx
// src/popup/App.tsx - Basic structure
import { useState } from 'react';

export default function App() {
  return (
    <div className="text-center text-slate-800 p-4 rounded-3xl flex flex-col gap-5 border border-slate-200 shadow-lg">
      <h1>My Extension</h1>
      <p>Status: {enabled ? 'Active' : 'Inactive'}</p>
    </div>
  );
}
```

```tsx
// src/popup/App.tsx - With state
import { useState, useEffect } from 'react';

export default function App() {
  const [enabled, setEnabled] = useState(false);
  
  useEffect(() => {
    chrome.storage.local.get(['enabled'], (result) => {
      setEnabled(result.enabled ?? false);
    });
  }, []);

  return (
    <div className="text-center text-slate-800 p-4 rounded-3xl flex flex-col gap-5 border border-slate-200 shadow-lg">
      <h1>My Extension</h1>
      <p>Status: {enabled ? 'Active' : 'Inactive'}</p>
    </div>
  );
}
```
````

--- 
scroll: true
---

```tsx
// src/popup/App.tsx - Full implementation
import { useState, useEffect } from 'react';

export default function App() {
  const [enabled, setEnabled] = useState(false);
  const [status, setStatus] = useState('idle');
  
  useEffect(() => {
    chrome.storage.local.get(['enabled'], (result) => {
      setEnabled(result.enabled ?? false);
    });
  }, []);

  const handleToggle = async () => {
    const newValue = !enabled;
    await chrome.storage.local.set({ enabled: newValue });
    setEnabled(newValue);
    
    // Notify background
    chrome.runtime.sendMessage({ 
      action: 'toggle', 
      enabled: newValue 
    });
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

<style scoped>
.slidev-code {
  font-size:.75rem;
  line-height: 1.2;
  max-height: calc(100vh - 500px);
  overflow-y: scroll;
}
</style>
---

# Vue.js Extension Popup

Alternative framework approach

<div class="grid grid-cols-2 gap-6">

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
<style scoped>
.popup-container {
  width: 320px;
  padding: 20px;
  background: linear-gradient(
    135deg, 
    #1a1a2e 0%, 
    #16213e 100%
  );
}

.status-card {
  padding: 12px;
  border-radius: 8px;
  background: rgba(255,255,255,0.1);
  margin: 16px 0;
}

.status-active {
  color: #4ade80;
}

.status-inactive {
  color: #f87171;
}

.toggle-btn {
  width: 100%;
  padding: 12px;
  border-radius: 8px;
  background: #3b82f6;
  color: white;
  font-weight: 600;
  transition: all 0.2s;
}

.toggle-btn:hover {
  background: #2563eb;
  transform: translateY(-1px);
}
</style>
```

</div>

---

# TypeScript for Extensions

Type-safe extension development

<div class="grid grid-cols-2 gap-6 mt-4">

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

export type ExtensionMessage = 
  | CaptureMessage;

// Type-safe message sender
export const sendMessage = <T extends CaptureMessage>(
  message: T
): Promise<unknown> => {
  return chrome.runtime.sendMessage(message);
};
```

```ts
// src/shared/types/chrome.d.ts

/// <reference types="chrome" />

declare namespace chrome.storage {
  interface StorageArea {
    get<T extends Record<string, unknown>>(
      keys: (keyof T)[]
    ): Promise<T>;
    
    set<T extends Record<string, unknown>>(
      items: T
    ): Promise<void>;
  }
}

// Usage in components
interface StorageState {
  enabled: boolean;
  theme: 'light' | 'dark';
  settings: {
    autoCapture: boolean;
    quality: number;
  };
}

// Type-safe storage access
const getState = async (): Promise<StorageState> => {
  return chrome.storage.local.get<StorageState>([
    'enabled', 
    'theme', 
    'settings'
  ]);
};
```

</div>

<style scoped>
.slidev-code {
  font-size:.50rem !important;
  line-height: 1.2 !important;
}
</style>
---

# Custom Hooks for Extensions

Reusable logic patterns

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


---

# Styling Solutions

Modern CSS approaches for extensions

<div class="grid grid-cols-3 gap-4 mt-6">

<div class="p-4 bg-white/5 rounded-xl border border-white/10">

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

<div class="p-4 bg-white/5 rounded-xl border border-white/10">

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

<div class="p-4 bg-white/5 rounded-xl border border-white/10">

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

</div>

---

# State Management Options

Handling complex extension state

```mermaid {scale: 0.7}
graph LR
    subgraph Storage["Chrome Storage"]
        LS[Local Storage]
        SS[Sync Storage]
    end
    
    subgraph Popup["Popup State"]
        RS[React State]
        ZS[Zustand Store]
    end
    
    subgraph Background["Background State"]
        BS[Service Worker]
    end
    
    LS <--> RS
    LS <--> ZS
    LS <--> BS
    SS <-.-> LS
    
    RS <--> ZS
    ZS <--> BS
```

<div class="grid grid-cols-2 gap-8 mt-6">

```ts
// Zustand store for extensions
import { create } from 'zustand';
import { persist } from 'zustand/middleware';

interface ExtensionState {
  enabled: boolean;
  settings: Settings;
  toggle: () => void;
  updateSettings: (s: Partial<Settings>) => void;
}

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


</div>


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
5. Wait 1-3 days

</v-clicks>

</div>

<div>

### Other Platforms

<div class="space-y-3">

<div class="p-3 bg-orange-500/20 rounded-lg border border-orange-500/30 flex items-center gap-3">
  <logos:firefox class="text-2xl text-orange-400" />
  <div>
    <div class="font-semibold">Firefox Add-ons</div>
    <div class="text-sm opacity-70">addons.mozilla.org</div>
  </div>
</div>

<div class="p-3 bg-blue-500/20 rounded-lg border border-blue-500/30 flex items-center gap-3">
  <logos:microsoft-edge class="text-2xl text-blue-400" />
  <div>
    <div class="font-semibold">Edge Add-ons</div>
    <div class="text-sm opacity-70">microsoftedge.microsoft.com</div>
  </div>
</div>

<div class="p-3 bg-green-500/20 rounded-lg border border-green-500/30 flex items-center gap-3">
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

<div class="space-y-4">

### Extension Fundamentals
- Manifest V3 is the future
- Service workers for background
- Message passing for communication
- Content scripts for page integration

</div>

<div class="space-y-4">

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
[Vite](https://vitejs.dev) · 
[React](https://react.dev) · 
[Vue](https://vuejs.org)

</div>

---
layout: center
class: text-center
---

# Thank You!

Questions?

<div class="mt-8 text-lg opacity-70">

Built with [Slidev](https://sli.dev)

</div>

<PoweredBySlidev class="mt-10" />
