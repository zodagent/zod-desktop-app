# zod-desktop-app

Desktop wrapper around the zod web app. Provides OS integration (filesystem, notifications, native menus) on top of the existing browser stack.

Part of the [zodagent](https://github.com/zodagent) ecosystem.

## Status

Scaffolding. Target hosts:

- **Tauri** (preferred) — small Rust core, system webview, no Chromium bundle
- **Electron** — fallback if Tauri constraints get in the way

## Layout (Tauri-shaped)

```
/
  src-tauri/              -- Rust host (commands, capabilities, tray, menus)
  src/                    -- web app sources (shared with zod-web-app)
    app.js
    router.js
    directives.js
    input.css
    vendors/              -- zinc, zixi, ztore, zlog, zcomponents, lucidicons
  tauri.conf.json         -- window, allowlist, bundle config
  package.json
```

## Vendors (planned)

- [`zinc`](../zinc), [`zixi`](../zixi), [`ztore`](../ztore), [`zlog`](../zlog), [`zcomponents`](../zinc/zcomponents.js)

## Bridge

Use Tauri's `invoke` for FS / shell / dialog and expose the same call surface as `window.zod.host.*` so the web app stays host-agnostic.
