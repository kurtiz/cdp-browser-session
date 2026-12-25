---
name: cdp-browser-session
description: Attach agent-browser to an existing signed-in Chromium browser over CDP for inspection and QA. Use when a task needs the user's current browser session, including Dia, Chrome, Chromium, Edge, or another CDP-compatible browser.
---

# Work with an existing CDP browser session

Use this skill when the task depends on a browser the user already has open, especially a signed-in session. `agent-browser` connects through Chrome DevTools Protocol (CDP). The browser must expose a CDP debugging endpoint; having a Chromium based browser installed is not enough. Firefox and other browsers without a compatible CDP endpoint are outside this workflow.

## Connect

1. Read the installed `agent-browser` core skill for current CLI syntax:

   ```sh
   agent-browser skills get core --full
   ```

2. Use the CDP port provided by the user or local setup. Dia often uses port 9222, but ports vary by browser and launch configuration.

   ```sh
   agent-browser --cdp 9222 tab list
   ```

   Try `--auto-connect` only when the environment documents or supports it. Prefer an explicit endpoint for an existing browser. A `/json/version` probe can return 404 even when the `agent-browser --cdp PORT` connection works; use the CLI connection result as the primary check.

3. Identify the intended tab from its title and URL. Tab IDs can change between runs. Take a fresh snapshot after selecting a tab:

   ```sh
   agent-browser --cdp 9222 tab t2
   agent-browser --cdp 9222 snapshot -i
   ```

If the endpoint is unavailable, check whether remote debugging is enabled and whether the browser is listening on the expected local port. Do not start another browser with the same user profile while it is open. Keep debugging endpoints bound to localhost; do not expose them to the network.

## Inspect and test

- For QA, open a labeled tab in the connected browser and work there so the user's original tab stays put:

  ```sh
  agent-browser --cdp 9222 tab new --label qa https://example.test/
  agent-browser --cdp 9222 wait --load networkidle
  agent-browser --cdp 9222 snapshot -i
  ```

- Confirm the new tab ID with `tab list` and select it explicitly when the active tab is ambiguous.
- Take a fresh `snapshot -i` before using element refs. Refs such as `@e7` can change after navigation or rerender; reacquire them.
- Use `eval` for read-only measurements such as URL, title, visible text, and element bounds. Save screenshots to a task-specific location under `/tmp` and inspect them when visual layout matters.
- Treat authenticated tabs and page content as sensitive. Do not copy cookies, local storage, passwords, or session tokens into files or chat output.
- Keep production inspection read-only by default. Submit forms, create or delete records, change settings, or make purchases only when the user specifically asks for that action and the action is authorized.

### Tours and network emulation

- For guided tours, inspect the current instruction, route, highlighted target, target bounds, and popover bounds. Wait for the page and target to load before marking a step missing. Advance only through steps that do not submit business data. Close or skip the tour before starting another. Tour progress may be saved when a guide is started, skipped, or advanced; mention that when it matters.
- For offline checks, use a QA tab and restore online mode immediately, even if the check fails. CDP offline emulation may affect the whole browser context; verify both `navigator.onLine` and the app's offline indicator.
- For latency checks, use DevTools network throttling or a CDP `Network.emulateNetworkConditions` call scoped to the QA page. `agent-browser network route` intercepts or mocks requests; it does not add latency.
- If Chrome DevTools MCP tools are available, use `list_pages`, then emulate network conditions on the QA page and reset them afterward. Those tools may attach only to Google Chrome and may not work with Dia or another browser. Report the limitation instead of launching another browser when the user asked to use their existing session.

## Leave the browser as found

1. Close only the labeled QA tab(s), never all tabs:

   ```sh
   agent-browser --cdp 9222 tab close t9
   ```

2. Restore any viewport, offline setting, color scheme, or other emulation state you changed.
3. Check `tab list` to confirm the user's original tab remains open. Disconnecting `agent-browser` does not require quitting the browser.

## Troubleshooting

- Check the actual browser and port before retrying. Do not assume a previous connection still works.
- If the endpoint responds but `agent-browser` cannot connect, use the exact CLI error to check the host, port, and CDP compatibility. A browser-specific debugging protocol may not be compatible even if it is Chromium based.
- On macOS, `lsof -nP -iTCP:PORT -sTCP:LISTEN` can check for a local listener. Use the equivalent listener check on other operating systems.
- If no listener exists, tell the user to enable or launch that browser with remote debugging before continuing. Do not expose the endpoint beyond localhost.
- If Chrome DevTools MCP reports `DevToolsActivePort` and the user asked for Dia or another existing browser, use the documented CDP endpoint instead; MCP may only attach to Chrome.
