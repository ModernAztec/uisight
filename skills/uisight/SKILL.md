---
name: uisight
license: MIT
description: >-
  Measure and audit web/responsive UIs with uisight — contrast, touch targets,
  overflow, theme drift, and WCAG findings as text. Use when checking a web UI
  client, localhost app, or responsive layout across mobile and desktop; prefer
  the one-shot CLI report for surveys and MCP tools when driving a live session.
---

# uisight

[uisight](https://github.com/sololabstr/uisight) measures web UIs for agents. Prefer it over screenshot-only review when you need contrast ratios, touch-target sizes, overflow, or light/dark theme drift with selectors attached.

Web and responsive UIs only — not native iOS/Android apps.

## When to use

- Audit a public URL or `http://localhost:...` web client
- Compare mobile vs desktop, or light vs dark
- Fix accessibility/layout bugs where vision alone cannot measure (e.g. 4.3:1 vs 4.5:1)
- Drive a shared live panel while the human watches or pins notes

## Prefer CLI for surveys

One-shot audit writes PNGs + `REPORT.md`. Read the report once instead of round-tripping MCP tools for a full-page survey:

```sh
npx -y uisight https://yourapp.com --theme both
```

Live panel (human + agent share the same sessions):

```sh
npx -y -p uisight uisight-panel http://localhost:3000
```

First run needs Playwright browsers (Chromium ~700 MB once):

```sh
npx playwright install chromium
# optional: real iOS Safari engine
npx playwright install webkit
```

In non-interactive environments set `UISIGHT_NO_INSTALL=1` and pre-install browsers yourself.

## MCP tools (interactive)

When the uisight MCP server is configured, use tools to act on a live session — not to survey an entire app:

| Tool | Use for |
|------|---------|
| `goto` | Open a URL (incl. localhost) on all sessions |
| `inspect` | Measured findings as text (contrast, touch targets, overflow, theme) |
| `see_screen` | Screenshot of the current shared frame (default scale 0.75) |
| `tap` / `type_text` / `scroll` | Drive the page while the human watches |
| `set_device` | Device profile or light/dark theme |
| `status` | URL, sessions, recent console/network errors |
| `marks` | Human-pinned notes + frames from the panel |

Cursor MCP config example:

```json
{
  "mcpServers": {
    "uisight": {
      "command": "npx",
      "args": ["-y", "-p", "uisight@latest", "uisight-mcp"]
    }
  }
}
```

Optional: `UISIGHT_TOOLS=core` (or a comma list) to shrink tool definitions.

## Workflow

1. Prefer `npx -y uisight <url> --theme both`, then read `REPORT.md`.
2. For a specific state (after login, after a tap), use MCP: `goto` → interact → `inspect`.
3. Fix findings by selector; re-`inspect` the same viewport/theme to confirm.
4. If the human pinned a bug in the panel, read `marks` before guessing.

## Limits

- Design mistakes that still measure clean (e.g. collided header) need `see_screen`.
- Contrast over photo backgrounds is skipped.
- iPhone profiles use WebKit, not an iOS Simulator.
- Everything runs locally; screens do not leave the machine.
