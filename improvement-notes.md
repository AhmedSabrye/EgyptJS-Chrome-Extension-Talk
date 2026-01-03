# Improvement Notes — Developing Extensions with Frontend Frameworks

## High-level summary (biggest issues)

- Narrative jumps into `manifest.json` details before giving a clear mental model of “what parts exist + how they talk”; put architecture earlier.
- Redundancy: “Manifest V2 vs V3” appears twice (once with hidden rows, then again fully) → merge into one progressive-reveal slide.
- Example consistency gaps (file names/paths, APIs returning Promises vs callbacks, `await` usage) risk confusing learners more than helping them.
- Too much code on a few slides (React full implementation, Vite config, TypeScript types) without an explicit “why this matters / what to copy” takeaway.
- Missing “real-world constraints” slide(s): MV3 service worker lifecycle pitfalls, CSP/remote code restrictions, cross-browser differences, and store review/privacy expectations.

## Suggested restructuring (cleaner flow)

- **Part 1**
  1. Architecture overview
  2. Component roles (popup/content/background/options)
  3. Manifest V3 (only fields you use)
  4. Message passing patterns
  5. MV2→MV3 changes + “what breaks”
  6. `declarativeNetRequest` example
- **Part 2**
  1. Why frameworks
  2. Project structure (align with tooling)
  3. Build tooling (pick Vite *or* Parcel; mention the other as alternative)
  4. Framework example (React *or* Vue)
  5. TypeScript + shared types
  6. State/storage patterns
  7. Styling options
- Add a short **“Gotchas & checklist”** slide right before Publishing.

## Slide-by-slide recommendations (takeaway + fixes)

### 1) Title: “Developing Extensions with Frontend Frameworks”

- **Takeaway:** You can build MV3 extensions with modern UI stacks safely and maintainably.
- **Fix:** Add a one-line promise: “By the end, you’ll know the architecture, MV3 constraints, and a working build setup.”

### 2) Agenda

- **Takeaway:** The roadmap.
- **Fix:** Make it match the actual deck: add “Build tooling (Vite/Parcel)” and “MV3 migration gotchas”.

### 3) Section: Part 1

- Fine.

### 4) Manifest V3 (large JSON)

- **Takeaway should be:** Manifest declares surfaces + permissions + scripts.
- **Fix:** Cut the manifest to only fields referenced later, and annotate “why each exists” (permissions vs host permissions vs matches).
- **Fix:** Consider replacing `<all_urls>` with a realistic example and explain why it’s risky.

### 5) Manifest V2 vs V3 (first table with hidden rows)

- **Takeaway:** MV3 changes background model + networking + security.
- **Fix:** Remove `opacity-0` rows; use one table with progressive reveal (`v-click`) so the slide is honest and readable.

### 6) Network Request Handling (webRequest vs DNR)

- **Takeaway:** Blocking requests moves from code to rules.
- **Fix:** Add a sentence clarifying scope: DNR is great for simple blocking/modifying; not a 1:1 replacement for arbitrary request logic.

### 7) Manifest V2 vs V3 (second table) — redundant

- **Fix:** Delete or merge into slide 5. If you keep one, keep the clearer full version and drop the earlier one.

### 8) Browser Extension Architecture (Mermaid) done

- **Takeaway:** These are the moving parts and who can access what.
- **Fix:** Move this slide *before* Manifest V3 so the manifest has context.

### 9) Content Scripts

- **Takeaway:** Content scripts touch the DOM but live in an isolated JS world.
- **Fix:** Reduce code to the 5–8 lines that illustrate the concept (DOM change + message listener).

### 10) Isolation Contexts (diagram)

- **Takeaway:** DOM shared, JS isolated; full APIs live in extension context.
- **Fix:** Add an explicit title on the slide itself and one “so what?” line: “To call privileged APIs, message the background.”

### 11) Background Service Workers

- **Takeaway:** Background is event-driven and can sleep.
- **Fix:** Add 1–2 bullets about lifecycle constraints (no DOM, can be terminated, persist state in storage).

### 12) Message Passing

- **Takeaway:** Pick the right messaging primitive for the job.
- **Fix:** Add a rule of thumb: `sendMessage` for single request/response, ports for streaming/long-lived.

### 13) Section: Part 2

- Fine.

### 14) Why Use Frontend Frameworks

- **Takeaway:** Frameworks reduce UI complexity and improve DX.
- **Fix:** “HMR” is not straightforward inside extension contexts; qualify it or replace with “faster iteration/dev server workflows”.

### 15) Project Structure

- **Takeaway:** Separate entry points; share logic.
- **Fix:** Align filenames with later slides (e.g., Vite config references `src/content/main.tsx` but tree shows `src/content/index.ts`). Pick one and keep it consistent.

### 16) Vite Configuration

- **Takeaway:** Multi-entry build outputs popup/options/content/background.
- **Fix:** Too dense: highlight only multi-entry `rollupOptions.input` and output naming constraint for content/background.
- **Fix:** Move HMR config to speaker notes or a “dev workflow” slide; qualify limitations.

### 17) Parcel Configuration

- **Takeaway:** Parcel can use the manifest as the entry graph.
- **Fix:** Competes with Vite. Unless the talk is “tooling survey,” pick one primary path and make the other a single comparison slide (“Vite vs Parcel: when to choose”).

### 18) React Extension Popup (magic-move)

- **Takeaway:** Popup UI is just a small SPA.
- **Fix:** First snippets reference `enabled` without defining it—looks like a bug. Define `enabled` from the start or label as pseudo-code.

### 19) React full implementation (scroll)

- **Takeaway:** Persist state in storage; notify background.
- **Fix:** Too long for a slide. Convert to a short excerpt + link/QR to full code.

### 20) Vue.js Extension Popup

- **Takeaway:** Same architecture, different framework.
- **Fix:** Consider dropping *either* React or Vue unless the audience needs both. If keeping both, add a comparison line: “Choose based on team stack; extension constraints are identical.”

### 21) TypeScript for Extensions

- **Takeaway:** Typed messages + typed storage reduce runtime bugs.
- **Fix:** Slide mixes concepts (messages + `chrome.d.ts` Promise typing). Split into two slides or simplify to one (typed messages end-to-end).

### 22) Custom Hooks

- **Takeaway:** Abstract extension-y concerns into reusable primitives.
- **Fix:** Show one hook (storage) + one-line mention of others, or show signatures and one usage example.

### 23) Styling Solutions

- **Takeaway:** Pick a styling strategy that fits bundle/runtime constraints.
- **Fix:** Add one extension-specific note: watch bundle size and CSP constraints depending on library.

### 24) State Management Options

- **Takeaway:** Decide the source of truth (UI vs background vs storage).
- **Fix:** Add a recommendation: for anything cross-surface, keep canonical state in background/storage, not only popup memory (popup dies on blur).

### 25) Publishing Your Extension

- **Takeaway:** Shipping requires assets + compliance + patience.
- **Fix:** Add one “review pitfalls” bullet: permissions justification, privacy policy/data collection, remote code/CSP, consistent screenshots.

### 26) Summary

- **Takeaway:** Architecture + MV3 constraints + modern UI workflow.
- **Fix:** Make bullets mirror the actual “big 5” lessons (include MV3 lifecycle + storage/state ownership).

### 27) Thank You

- Fine.

## Concrete high-impact edits (without rewriting everything)

- Merge the two “Manifest V2 vs V3” slides into one progressive-reveal slide; reclaim time for an MV3 “Gotchas” slide.
- Make all examples consistent (one project tree ↔ one Vite/Parcel approach ↔ matching file names).
- Shorten the longest code slides by 50–70% and replace with “pattern + link to full source.”
- Add a single “MV3 checklist” slide: service worker sleep, permissions/host permissions, CSP/remote code, messaging patterns, storage as source of truth, cross-browser note.

