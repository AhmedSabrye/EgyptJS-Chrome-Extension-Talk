---
theme: seriph
background: https://images.unsplash.com/photo-1558494949-ef010cbdcc31?w=1920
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
---

# Developing Extensions with Frontend Frameworks

Building Modern Browser Extensions

<div class="pt-12">
  <span @click="$slidev.nav.next" class="px-2 py-1 rounded cursor-pointer" hover="bg-white bg-opacity-10">
    Press Space to Continue <carbon:arrow-right class="inline"/>
  </span>
</div>

<div class="abs-br m-6 flex gap-2">
  <a href="https://github.com" target="_blank" class="text-xl slidev-icon-btn opacity-50 !border-none !hover:text-white">
    <carbon:logo-github />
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
transition: slide-up
---

# Browser Extension Architecture

The core components of a modern browser extension

```mermaid {scale: 0.75}
graph TB
    subgraph Extension["Browser Extension"]
        M[Manifest.json] --> BG[Background Script]
        M --> CS[Content Scripts]
        M --> P[Popup UI]
        M --> O[Options Page]
        
        BG <--> CS
        BG <--> P
        BG <--> O
    end
    
    subgraph Browser["Browser APIs"]
        T[Tabs API]
        S[Storage API]
        R[Runtime API]
        W[WebRequest API]
    end
    
    BG --> T
    BG --> S
    BG --> R
    BG --> W
```

<style>
.slidev-layout {
  background: linear-gradient(135deg, #1a1a2e 0%, #16213e 100%);
}
</style>

---
layout: two-cols
layoutClass: gap-8
---

# Manifest V3

The configuration heart of your extension

```json {all|3|4-7|8-17|18-21|all}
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
  "permissions": [
    "storage",
    "activeTab"
  ],
  "content_scripts": [{
    "matches": ["<all_urls>"],
    "js": ["content.js"]
  }]
}
```

::right::

<div class="mt-10">

## Key Changes in V3

<v-clicks>

- **Service Workers** replace background pages
- **Declarative** content blocking
- **Promise-based** APIs
- **Remote code** restrictions
- **Host permissions** separated

</v-clicks>

<div v-click class="mt-8 p-4 bg-orange-500/20 rounded-lg border border-orange-500/50">

⚠️ **Important**: Manifest V2 is deprecated and will be removed from Chrome

</div>

</div>

---

# Content Scripts

Injecting code into web pages

<div class="grid grid-cols-2 gap-8">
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

</div>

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
- 📱 Inconsistent UI patterns

</v-clicks>

</div>

<div v-click>

## Benefits With Frameworks

<div class="space-y-3">

<div class="p-3 bg-green-500/20 rounded-lg border border-green-500/50 flex items-center gap-3">
  <carbon:checkmark-filled class="text-green-400 text-xl" />
  <span>Reactive state management</span>
</div>

<div class="p-3 bg-green-500/20 rounded-lg border border-green-500/50 flex items-center gap-3">
  <carbon:checkmark-filled class="text-green-400 text-xl" />
  <span>Component-based architecture</span>
</div>

<div class="p-3 bg-green-500/20 rounded-lg border border-green-500/50 flex items-center gap-3">
  <carbon:checkmark-filled class="text-green-400 text-xl" />
  <span>Hot Module Replacement</span>
</div>

<div class="p-3 bg-green-500/20 rounded-lg border border-green-500/50 flex items-center gap-3">
  <carbon:checkmark-filled class="text-green-400 text-xl" />
  <span>TypeScript integration</span>
</div>

<div class="p-3 bg-green-500/20 rounded-lg border border-green-500/50 flex items-center gap-3">
  <carbon:checkmark-filled class="text-green-400 text-xl" />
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

```bash {all|2-5|6-9|10-13|14-17}
my-extension/
├── src/
│   ├── popup/
│   │   ├── App.tsx
│   │   └── main.tsx
│   ├── content/
│   │   ├── App.tsx
│   │   └── main.tsx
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

<div class="mt-6">

## Entry Points

<v-clicks>

**Popup** - Main extension UI
- Shown when clicking the icon
- Limited to 800x600px
- Closes when focus is lost

**Content** - Page injection
- Runs within web pages
- Can modify page DOM
- Isolated JavaScript context

**Background** - Service worker
- No DOM access
- Handles events & APIs
- Manages extension state

**Options** - Settings page
- Full-page settings UI
- Persistent navigation

</v-clicks>

</div>

---

# Vite Configuration for Extensions

Setting up the build system

```ts {all|4-12|14-27|29-39}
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
    <div className="popup-container">
      <h1>My Extension</h1>
      <p>Status: {enabled ? 'Active' : 'Inactive'}</p>
    </div>
  );
}
```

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
    <div className="popup-container">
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

# Vue.js Extension Popup

Alternative framework approach

<div class="grid grid-cols-2 gap-6">

```vue {all|1-12|14-28|30-38}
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

```ts {all|1-14|16-27}
// src/shared/types/messages.ts

export interface MessageBase {
  action: string;
}

export interface CaptureMessage extends MessageBase {
  action: 'capture';
  format: 'png' | 'jpeg' | 'webp';
  quality: number;
}

export interface ToggleMessage extends MessageBase {
  action: 'toggle';
  enabled: boolean;
}

export type ExtensionMessage = 
  | CaptureMessage 
  | ToggleMessage;

// Type-safe message sender
export const sendMessage = <T extends ExtensionMessage>(
  message: T
): Promise<unknown> => {
  return chrome.runtime.sendMessage(message);
};
```

```ts {all|1-15|17-32}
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

---

# Custom Hooks for Extensions

Reusable logic patterns

```tsx {all|1-22|24-46}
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

# Content Script with React

Injecting React components into pages

<div class="grid grid-cols-2 gap-6">

```tsx {all|1-8|10-25|27-35}
// src/content/main.tsx
import { createRoot } from 'react-dom/client';
import { ContentOverlay } from './ContentOverlay';

// Create container for React
const container = document.createElement('div');
container.id = 'extension-root';
document.body.appendChild(container);

// Style isolation with Shadow DOM
const shadow = container.attachShadow({ mode: 'open' });
const mountPoint = document.createElement('div');
shadow.appendChild(mountPoint);

// Inject styles into shadow DOM
const styleSheet = document.createElement('style');
styleSheet.textContent = `
  .overlay {
    position: fixed;
    z-index: 999999;
    /* ... more styles */
  }
`;
shadow.appendChild(styleSheet);

// Mount React app
const root = createRoot(mountPoint);
root.render(<ContentOverlay />);

// Cleanup on extension reload
chrome.runtime.onMessage.addListener((msg) => {
  if (msg.action === 'unmount') {
    root.unmount();
    container.remove();
  }
});
```

```tsx
// src/content/ContentOverlay.tsx
import { useState, useEffect } from 'react';

export function ContentOverlay() {
  const [visible, setVisible] = useState(false);
  const [position, setPosition] = useState({ x: 0, y: 0 });

  useEffect(() => {
    const handleMessage = (message: any) => {
      if (message.action === 'showOverlay') {
        setVisible(true);
        setPosition(message.position);
      }
    };

    chrome.runtime.onMessage.addListener(handleMessage);
    return () => {
      chrome.runtime.onMessage.removeListener(handleMessage);
    };
  }, []);

  if (!visible) return null;

  return (
    <div 
      className="overlay"
      style={{ 
        left: position.x, 
        top: position.y 
      }}
    >
      <div className="overlay-content">
        <h3>Extension Overlay</h3>
        <button onClick={() => setVisible(false)}>
          Close
        </button>
      </div>
    </div>
  );
}
```

</div>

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

<div>

### Persistence Strategies

<v-clicks>

**Chrome Storage API**
- Syncs across devices
- Survives reinstalls
- Limited to 5MB

**IndexedDB**
- Larger storage
- Complex queries
- Content script access

**In-Memory**
- Fast access
- Lost on reload
- Good for temp state

</v-clicks>

</div>

</div>

---
layout: section
background: https://images.unsplash.com/photo-1517694712202-14dd9538aa97?w=1920
---

# Best Practices
## Tips for Extension Development

---

# Development Workflow

Efficient extension development setup

<div class="grid grid-cols-2 gap-8 mt-6">

<div>

### Hot Module Replacement

```bash
# Terminal 1: Build with watch
npm run dev

# The extension auto-reloads on changes
```

<div class="mt-6 p-4 bg-blue-500/20 rounded-lg border border-blue-500/50">

**Tip**: Use `vite-plugin-web-extension` for seamless HMR

```ts
import webExtension from 'vite-plugin-web-extension';

export default defineConfig({
  plugins: [
    react(),
    webExtension({
      manifest: 'manifest.json',
    }),
  ],
});
```

</div>

</div>

<div>

### Extension Developer Tools

<v-clicks>

1. **Chrome DevTools** - Inspect popup/background
2. **React DevTools** - Component debugging
3. **Redux DevTools** - State inspection
4. **Console Logging** - Essential debugging

</v-clicks>

<div v-click class="mt-6 p-4 bg-amber-500/20 rounded-lg border border-amber-500/50">

**Debug Background Workers**

```ts
// Open dedicated devtools
chrome://extensions → 
  Your Extension → 
    "Inspect views: service worker"
```

</div>

</div>

</div>

---

# Security Best Practices

Keeping your extension safe

<div class="grid grid-cols-2 gap-6 mt-6">

<div class="space-y-4">

<div class="p-4 bg-red-500/20 rounded-lg border border-red-500/50">

### ❌ Never Do

```js
// Executing arbitrary code
eval(userInput);

// Inline event handlers
element.innerHTML = 
  `<div onclick="${code}">`;

// Storing secrets in code
const API_KEY = "sk-secret123";
```

</div>

</div>

<div class="space-y-4">

<div class="p-4 bg-green-500/20 rounded-lg border border-green-500/50">

### ✅ Always Do

```js
// Use Content Security Policy
// manifest.json
{
  "content_security_policy": {
    "extension_pages": 
      "script-src 'self'; object-src 'self'"
  }
}

// Sanitize user input
import DOMPurify from 'dompurify';
const clean = DOMPurify.sanitize(dirty);

// Minimum permissions
"permissions": ["activeTab"]
// NOT: ["<all_urls>"]
```

</div>

</div>

</div>

<div v-click class="mt-6 p-4 bg-purple-500/20 rounded-lg border border-purple-500/50">

**Principle of Least Privilege**: Only request permissions you actually need, and prefer `activeTab` over broad host permissions when possible.

</div>

---

# Performance Optimization

Building efficient extensions

<div class="grid grid-cols-2 gap-8 mt-4">

<div>

### Bundle Size Matters

```ts
// vite.config.ts
export default defineConfig({
  build: {
    rollupOptions: {
      output: {
        manualChunks: {
          vendor: ['react', 'react-dom'],
        },
      },
    },
    minify: 'terser',
    terserOptions: {
      compress: {
        drop_console: true,
      },
    },
  },
});
```

<v-click>

### Tree Shaking

```ts
// ❌ Imports entire library
import _ from 'lodash';

// ✅ Only imports what's needed
import debounce from 'lodash/debounce';
```

</v-click>

</div>

<div>

### Memory Management

```ts
// Clean up event listeners
useEffect(() => {
  const handler = () => { /* ... */ };
  chrome.tabs.onUpdated.addListener(handler);
  
  return () => {
    chrome.tabs.onUpdated.removeListener(handler);
  };
}, []);

// Avoid memory leaks in content scripts
window.addEventListener('unload', () => {
  cleanupResources();
});
```

<v-click>

<div class="mt-4 p-3 bg-blue-500/20 rounded border border-blue-500/50">

**Service Worker Tips**
- Use IndexedDB, not in-memory cache
- Keep handlers lightweight
- Avoid long-running tasks

</div>

</v-click>

</div>

</div>

---

# Testing Extensions

Ensuring quality and reliability

```ts {all|2-15|17-32}
// __tests__/popup.test.tsx
import { render, screen, fireEvent } from '@testing-library/react';
import { vi } from 'vitest';
import App from '../src/popup/App';

// Mock Chrome APIs
vi.mock('chrome', () => ({
  storage: {
    local: {
      get: vi.fn().mockResolvedValue({ enabled: false }),
      set: vi.fn().mockResolvedValue(undefined),
    },
  },
  runtime: {
    sendMessage: vi.fn(),
  },
}));

describe('Popup App', () => {
  it('renders and toggles state', async () => {
    render(<App />);
    
    // Check initial state
    expect(screen.getByText('Enable')).toBeInTheDocument();
    
    // Toggle
    fireEvent.click(screen.getByText('Enable'));
    
    // Verify storage was updated
    expect(chrome.storage.local.set).toHaveBeenCalledWith({
      enabled: true,
    });
  });
});
```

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

<div v-click class="mt-4 p-3 bg-yellow-500/20 rounded border border-yellow-500/50">

⚠️ **Review Tips**
- Clear privacy policy
- Justify all permissions
- No hidden functionality

</div>

</div>

<div>

### Other Platforms

<div class="space-y-3">

<div class="p-3 bg-orange-500/20 rounded-lg border border-orange-500/30 flex items-center gap-3">
  <carbon:logo-firefox class="text-2xl text-orange-400" />
  <div>
    <div class="font-semibold">Firefox Add-ons</div>
    <div class="text-sm opacity-70">addons.mozilla.org</div>
  </div>
</div>

<div class="p-3 bg-blue-500/20 rounded-lg border border-blue-500/30 flex items-center gap-3">
  <carbon:edge class="text-2xl text-blue-400" />
  <div>
    <div class="font-semibold">Edge Add-ons</div>
    <div class="text-sm opacity-70">microsoftedge.microsoft.com</div>
  </div>
</div>

<div class="p-3 bg-green-500/20 rounded-lg border border-green-500/30 flex items-center gap-3">
  <carbon:application class="text-2xl text-green-400" />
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
