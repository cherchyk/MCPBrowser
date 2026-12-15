# ✅ MCPBrowser (MCP Browser)

[![VS Code Marketplace](https://img.shields.io/visual-studio-marketplace/v/cherchyk.mcpbrowser.svg)](https://marketplace.visualstudio.com/items?itemName=cherchyk.mcpbrowser)
[![npm version](https://img.shields.io/npm/v/mcpbrowser.svg)](https://www.npmjs.com/package/mcpbrowser)
[![Claude Desktop](https://img.shields.io/badge/Claude-Desktop-5865F2?logo=anthropic)](https://modelcontextprotocol.io/quickstart/user)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

> ⚠️ **Security Notice:** MCPBrowser extracts webpage content and provides it to your AI agent (e.g., GitHub Copilot, Claude, Kiro, Antigravity), which then sends it to the LLM provider it uses (e.g., Anthropic, OpenAI, GitHub) for processing. Make sure you trust both your agent and the LLM provider — especially when accessing pages with sensitive or private data. MCPBrowser combines private data access, untrusted content exposure, and external communication (the MCP "[lethal trifecta](https://blog.modelcontextprotocol.io/posts/2026-03-16-tool-annotations/)") — all tool annotations accurately declare these risks so MCP clients can enforce appropriate safety controls. See [MCP_COMPLIANCE.md](docs/MCP_COMPLIANCE.md) for details.

> 💡 **Why MCPBrowser over Puppeteer/Playwright MCP servers?** Puppeteer and Playwright are browser automation libraries — their MCP servers give agents raw, low-level browser commands. MCPBrowser uses Puppeteer under the hood and was built specifically for AI agents, adding an intelligence layer that handles the hard parts automatically.
>
> The agent gets clean HTML (90% smaller), automatic SPA detection (React, Vue, Angular), authentication flow handling (SSO, redirects, multi-step login), form discovery with multi-field filling, structured responses with next-step guidance, domain-based tab reuse, and instant DOM re-extraction without page reloads. Each MCPBrowser tool call replaces 5-8 raw browser automation calls — a typical 4-step workflow in MCPBrowser would take 20+ calls with Puppeteer/Playwright MCP, saving tokens and making the agent significantly faster. [See full comparison below.](#why-mcpbrowser-over-puppeteerplaywright-mcp-servers)

**MCPBrowser is an MCP browser server that gives AI assistants the ability to browse web pages using a real Chrome, Edge, or Brave browser.** This browser-based MCP server fetches any web page — especially those protected by authentication, CAPTCHAs, anti-bot protection, or requiring JavaScript rendering. Uses your real browser for web automation so you can log in normally, then automatically extracts content. Works with corporate SSO, login forms, Cloudflare, and JavaScript-heavy sites (SPAs, dashboards).

This is an [MCP (Model Context Protocol)](https://modelcontextprotocol.io/) server using [stdio transport](https://modelcontextprotocol.io/docs/concepts/transports#stdio). Your AI assistant uses this web browser MCP server when standard HTTP requests fail — pages requiring authentication, CAPTCHA protection, or heavy JavaScript (SPAs). Once connected, the browser MCP server can navigate through websites, interact with elements, and send HTML back to the AI assistant. This gives your AI the ability to browse the web just like you do.

Example workflow for AI assistant to use MCPBrowser

```
1. browser_fetch_webpage    → Load the login page
2. browser_type_text        → Enter username and password (multiple fields at once)
3. browser_click_element    → Click "Sign In"
4. browser_get_current_html → Extract the content after login
```

## Why MCPBrowser over Puppeteer/Playwright MCP servers?

Puppeteer and Playwright are browser automation libraries — their MCP servers expose low-level browser commands and the agent has to handle SPAs, auth flows, messy HTML, and edge cases on its own. **MCPBrowser was built specifically for AI agents.** It uses Puppeteer under the hood and adds an intelligence layer so the agent can focus on the task instead of fighting the browser.

|                       | MCPBrowser                                                                                                                   | Puppeteer/Playwright MCP                                          |
| --------------------- | ---------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------- |
| **HTML output**       | Clean, LLM-optimized (~90% smaller) — strips scripts, styles, SVGs, tracking attrs, converts relative URLs                   | Raw DOM                                                           |
| **SPA support**       | Auto-detects React, Vue, Angular, Svelte, Next.js, Nuxt — applies framework-aware wait strategies                            | Agent must configure waits manually                               |
| **Authentication**    | Detects login pages, SSO redirects, multi-step auth — follows redirect chains, two-phase timeouts (5s SSO → 20min manual)    | Agent must script each auth step                                  |
| **Form interaction**  | `browser_detect_forms` discovers all fields, labels, constraints; `browser_type_text` fills multiple fields at once          | One field at a time, manual selectors                             |
| **Response format**   | Typed, structured with `nextSteps` guidance — soft vs hard failure distinction with recovery actions                         | Raw results, generic errors                                       |
| **Tab management**    | Domain-pooled — reuses tabs, survives browser reconnection                                                                   | New context per request                                           |
| **DOM re-extraction** | `browser_get_current_html` — instant, no reload (10-50x faster)                                                              | Must re-fetch full page                                           |
| **Plugin system**     | Detects known sites by URL/DOM patterns, offers site-specific actions with confidence scoring                                | N/A                                                               |
| **Built for**         | AI agents                                                                                                                    | Browser test automation                                           |
| **Agent efficiency**  | 1 tool call replaces 5-8 raw browser calls — a 4-step login flow takes 4 calls instead of 20+, saving tokens and round-trips | Each step (navigate, wait, query, type, click) is a separate call |

## Contents

- [Why MCPBrowser over Puppeteer/Playwright MCP servers?](#why-mcpbrowser-over-puppeteerplaywright-mcp-servers)
- [Requirements](#requirements)
- [Installation](#installation)
  - [VS Code Extension](#option-1-vs-code-extension)
  - [Claude Code](#option-2-claude-code)
  - [Claude Desktop](#option-3-claude-desktop)
  - [npm Package](#option-4-npm-package)
- [MCP Tools](#mcp-tools)
  - [browser_fetch_webpage](#browser_fetch_webpage)
  - [browser_execute_javascript](#browser_execute_javascript)
  - [browser_click_element](#browser_click_element)
  - [browser_type_text](#browser_type_text)
  - [browser_upload_files](#browser_upload_files)
  - [browser_download_file](#browser_download_file)
  - [browser_get_current_html](#browser_get_current_html)
  - [browser_scroll_page](#browser_scroll_page)
  - [browser_take_screenshot](#browser_take_screenshot)
  - [browser_close_tab](#browser_close_tab)
- [Microsoft Word Online Plugin](#microsoft-word-online-plugin)
- [Developing Actions](#developing-actions)
- [CLI Mode](#cli-mode)
- [Configuration](#configuration-optional)
- [Troubleshooting](#troubleshooting)
- [Links](#links)

## Requirements

- Chrome, Edge, or Brave browser
- [Node.js 18+](https://nodejs.org/) (includes npm)

> **Note:** Node.js must be installed on your system. The VS Code extension and npm package both require Node.js to run the MCP server. Download from [nodejs.org](https://nodejs.org/) if not already installed.

## Installation

The registration examples include `--allow-remote=all` for npm 12 compatibility with registries that serve tarballs from another hostname. This permits remote package URLs, including dependencies, for that invocation only; it does not change global npm settings or select a different registry. Use only with trusted download hosts and your organization's approval.

| #   | Platform                                         | Difficulty  |
| --- | ------------------------------------------------ | ----------- |
| 1   | [VS Code Extension](#option-1-vs-code-extension) | One Click   |
| 2   | [Claude Code](#option-2-claude-code)             | One Command |
| 3   | [OpenClaw](#option-3-openclaw)                   | One Command |
| 4   | [Claude Desktop](#option-4-claude-desktop)       | Manual      |
| 5   | [npm Package](#option-5-npm-package)             | Manual      |

### Option 1: VS Code Extension

Install from [VS Code Marketplace](https://marketplace.visualstudio.com/items?itemName=cherchyk.mcpbrowser) or [Open VSX Registry](https://open-vsx.org/extension/cherchyk/mcpbrowser), or run:

```bash
code --install-extension cherchyk.mcpbrowser
```

The extension automatically installs and configures everything for your AI agent (GitHub Copilot, Kiro Agent, Antigravity Agent). Also works with VSCodium and other Open VSX-compatible editors.

### Option 2: Claude Code

```bash
claude mcp add mcpbrowser --scope user -- npx -y --allow-remote=all mcpbrowser@latest
```

Verify it's working:

```bash
claude mcp list
```

You should see:

```
mcpbrowser: npx -y --allow-remote=all mcpbrowser@latest - ✓ Connected
```

That's it! Ask Claude to fetch any protected page:

> "Fetch https://portal.azure.com using mcpbrowser"

### Option 3: OpenClaw

[OpenClaw](https://openclaw.ai/) is a personal AI assistant that runs on your devices. Add MCPBrowser to give it browser automation capabilities:

```bash
openclaw mcp add mcpbrowser -- npx -y --allow-remote=all mcpbrowser@latest
```

Verify it's working:

```bash
openclaw mcp list
```

Now OpenClaw can browse authenticated pages, fill forms, and interact with web apps using your existing browser sessions.

### Option 4: Claude Desktop

Add to your config file (create it if it doesn't exist):

**Windows:** `%APPDATA%\Claude\claude_desktop_config.json` (e.g., `C:\Users\<username>\AppData\Roaming\Claude\claude_desktop_config.json`)  
**Mac:** `~/Library/Application Support/Claude/claude_desktop_config.json`

```json
{
  "mcpServers": {
    "MCPBrowser": {
      "command": "npx",
      "args": ["-y", "--allow-remote=all", "mcpbrowser@latest"]
    }
  }
}
```

Restart Claude Desktop after saving.

### Option 5: npm Package

For VS Code, Kiro, Antigravity, or other editors — manual MCP setup. Add to your `mcp.json`:

**Windows:** `%APPDATA%\Code\User\mcp.json`
**Mac/Linux:** `~/.config/Code/User/mcp.json`

```json
{
  "servers": {
    "MCPBrowser": {
      "type": "stdio",
      "command": "npx",
      "args": ["-y", "--allow-remote=all", "mcpbrowser@latest"]
    }
  }
}
```

## MCP Tools

### `browser_fetch_webpage`

Fetches web pages using your Chrome/Edge/Brave browser. Handles authentication, CAPTCHA, SSO, anti-bot protection, and JavaScript-heavy sites. Opens the URL in a browser tab (reuses existing tab for same domain) and waits for the page to fully load before returning content. **Automatically detects SPAs** (React, Vue, Angular) and waits for JavaScript to render content.

**Parameters:**

- `url` (string, required) - The URL to fetch
- `removeUnnecessaryHTML` (boolean, optional, default: `true`) - Remove unnecessary HTML for size reduction by ~90%
- `postLoadWait` (number, optional, default: `0`) - Additional milliseconds to wait after page load before extracting HTML. Use for pages that need extra time to render.

**Examples:**

```javascript
// Basic fetch
{ url: "https://example.com" }

// Fetch with extra wait time for slow-rendering pages
{ url: "https://dashboard.example.com", postLoadWait: 2000 }

// Keep full HTML without cleanup
{ url: "https://example.com", removeUnnecessaryHTML: false }
```

---

### `browser_execute_javascript`

Executes a JavaScript snippet in the active page context and returns the result with metadata (execution time, truncation flag, URL-change flag). Use this for structured extraction (e.g., inbox rows) or JS-driven UI actions that are unreliable via protocol clicks.

**⚠️ Note:** Page must be already loaded via `browser_fetch_webpage` first.

**Parameters:**

- `url` (string, required) - The URL of the page (must match a previously fetched page)
- `script` (string, required) - JavaScript source to execute in the page context
- `timeoutMs` (number, optional, default: `30000`, max: `60000`) - Execution timeout
- `returnType` (string, optional, default: `json`) - `json` | `text` | `void`

**Returns:** Serialized result (`outerHTML` for DOM nodes), `type`, `executionTimeMs`, `truncated`, `urlChanged`, `currentUrl`, and structured `error` when the script throws or times out.

**Example:**

```json
{
  "action": "browser_execute_javascript",
  "url": "https://mail.google.com/",
  "script": "[...document.querySelectorAll('tr.zA')].slice(0,5).map((row,i)=>({index:i+1,sender:row.querySelector('.zF,.yP')?.textContent,subject:row.querySelector('.bog')?.textContent}))",
  "timeoutMs": 30000,
  "returnType": "json"
}
```

---

### `browser_click_element`

Clicks on any clickable element (buttons, links, divs with onclick handlers, etc.). Can target by CSS selector or visible text content. Automatically scrolls element into view and waits for page stability after clicking.

**⚠️ Note:** Page must be already loaded via `browser_fetch_webpage` first.

**Parameters:**

- `url` (string, required) - The URL of the page (must match a previously fetched page)
- `selector` (string, optional) - CSS selector for the element (e.g., `#submit-btn`, `.login-button`)
- `text` (string, optional) - Text content to search for if selector not provided (e.g., "Sign In", "Submit")
- `returnHtml` (boolean, optional, default: `true`) - Whether to wait for stability and return HTML after clicking. Set to `false` for fast form interactions (checkboxes, radio buttons)
- `removeUnnecessaryHTML` (boolean, optional, default: `true`) - Remove unnecessary HTML for size reduction. Only used when `returnHtml` is `true`
- `postClickWait` (number, optional, default: `1000`) - Milliseconds to wait after click for SPAs to render dynamic content
- `waitForElementTimeout` (number, optional, default: `1000`) - Maximum time to wait for element in milliseconds

**Examples:**

```javascript
// Click by text content
{ url: "https://example.com", text: "Sign In" }

// Click by CSS selector
{ url: "https://example.com", selector: "#login-button" }

// Click without waiting for HTML (fast checkbox toggle)
{ url: "https://example.com", selector: "#agree-checkbox", returnHtml: false }

// Click with custom wait time
{ url: "https://example.com", text: "Load More", postClickWait: 2000 }
```

**Fallback behavior:** If the native click times out after locating the element, MCPBrowser automatically retries with a JavaScript-based click and returns `fallbackUsed`, `nativeAttempt`, and `fallbackAttempt` metadata. If both attempts fail, the response lists both errors so you can choose another strategy.

---

### `browser_download_file`

Click an observed download control in the signed-in browser, wait for a single download to complete, and save it locally without overwriting existing files. Load the page with `browser_fetch_webpage` first.

```json
{
  "url": "https://example.com/reports",
  "selector": "#download-report",
  "outputPath": "C:\\Users\\me\\Downloads\\report.pdf",
  "timeoutMs": 30000
}
```

`url`, `selector`, and `outputPath` are required. The destination must be an absolute new file path in an existing writable directory. `timeoutMs` is the wait for completion after the click (default 30000, maximum 120000). A loopback browser connection is required; WSL destinations must be on `/mnt/<drive>/`. The destination filesystem must support hard links, used to publish the completed file atomically without overwriting a concurrently created file.

The tool returns `status: "completed"`, `outputPath`, the server's `suggestedFilename`, and verified byte `size`, never file contents. HTTP attachments and generated blob downloads are supported. The first download from a frame already in the current page is captured; downloads in new tabs, new frames, and OS Save As dialogs are unsupported. The page is brought to the front for the click, which is not retried automatically.

**Shared-session limitation:** Download capture temporarily changes the download folder for the entire browser context and restores browser-default behavior afterward, not an unknown override from another automation client. Avoid other downloads during capture. Other captured downloads and any remaining staging files are preserved with a warning containing their location; files in staging use browser GUID filenames. Only one MCPBrowser download capture can run at a time. Timeouts attempt to cancel the captured download; inspect browser/page state before retrying because the click may already have had side effects. Browser safety checks still apply; downloaded files are untrusted and are never executed automatically.

---

### `browser_upload_files`

Select local files in a standard `input[type="file"]`, including visually hidden inputs. Load the page with `browser_fetch_webpage` first.

```json
{
  "url": "https://example.com/attachments",
  "selector": "input[type=\"file\"]",
  "filePaths": ["C:\\Users\\me\\Documents\\report.pdf"]
}
```

`url`, `selector`, and `filePaths` are required. Paths must be absolute and identify readable regular files accessible to the browser on the same machine. Multiple paths require an input with the `multiple` attribute. In WSL, use `/mnt/<drive>/` paths shared with the Windows browser. A loopback browser connection is required; remote browser connections are rejected because file transport is not supported.

The response reports `status: "selected"` and filenames with byte sizes, never file contents. Selection replaces the input's existing files and may immediately send files to the website: authorize the files and destination before calling. Selection does not verify server acceptance or upload completion; inspect the page before retrying, and submit the form separately if needed. Directory uploads, drag-and-drop-only controls, and OS file pickers are not supported.

---

### `browser_type_text`

Types text into one or more input fields in a single call. Supports filling entire forms at once for efficient automation. Automatically clears existing text by default.

**⚠️ Note:** Page must be already loaded via `browser_fetch_webpage` first.

**Parameters:**

- `url` (string, required) - The URL of the page (must match a previously fetched page)
- `fields` (array, required) - Array of fields to fill. Each field object contains:
  - `selector` (string, required) - CSS selector for the input element (e.g., `#username`, `input[name="email"]`)
  - `text` (string, required) - Text to type into the field
  - `clear` (boolean, optional, default: `true`) - Whether to clear existing text first
  - `waitForElementTimeout` (number, optional, default: `5000`) - Maximum time to wait for element in milliseconds
- `returnHtml` (boolean, optional, default: `true`) - Whether to wait for stability and return HTML after typing
- `removeUnnecessaryHTML` (boolean, optional, default: `true`) - Remove unnecessary HTML for size reduction. Only used when `returnHtml` is `true`
- `postTypeWait` (number, optional, default: `1000`) - Milliseconds to wait after typing for SPAs to render dynamic content

**Examples:**

```javascript
// Fill multiple fields at once (login form)
{
  url: "https://example.com/login",
  fields: [
    { selector: "#username", text: "john@example.com" },
    { selector: "#password", text: "secretpass123" }
  ]
}

// Single field input
{ url: "https://example.com", fields: [{ selector: "#search", text: "query" }] }

// Append text without clearing
{ url: "https://example.com", fields: [{ selector: "#notes", text: " additional text", clear: false }] }

// Fast form fill without HTML return
{
  url: "https://example.com/signup",
  fields: [
    { selector: "#firstName", text: "John" },
    { selector: "#lastName", text: "Doe" },
    { selector: "#email", text: "john@example.com" }
  ],
  returnHtml: false
}
```

**Error handling:** If a field fails, the response indicates:

- Which field number failed (e.g., "Failed on field 2 of 3")
- Which fields were successfully filled
- Clear guidance to NOT re-type already filled fields

---

### `browser_get_current_html`

Gets the current HTML from an already-loaded page **WITHOUT** navigating or reloading. Much faster than `browser_fetch_webpage` since it only extracts the current DOM state. Use this after interactions (click, type) to get the updated page content efficiently.

**⚠️ Note:** Page must be already loaded via `browser_fetch_webpage` first.

**Parameters:**

- `url` (string, required) - The URL of the page (must match a previously fetched page)
- `removeUnnecessaryHTML` (boolean, optional, default: `true`) - Remove unnecessary HTML for size reduction by ~90%

**Examples:**

```javascript
// Get current HTML after interactions
{ url: "https://example.com" }

// Get full HTML without cleanup
{ url: "https://example.com", removeUnnecessaryHTML: false }
```

**Performance comparison:**

- `browser_fetch_webpage`: 2-5 seconds (full page reload)
- `browser_get_current_html`: 0.1-0.3 seconds (just extracts HTML) ✅

---

### `browser_scroll_page`

Scrolls within an already-loaded page. Use before `browser_take_screenshot` to capture different parts of the page, or to bring elements into view before interaction. Supports multiple scroll modes:

- **By direction**: Scroll up/down/left/right by pixel amount
- **To element**: Scroll until a specific element is visible
- **To position**: Scroll to absolute coordinates

**⚠️ Note:** Page must be already loaded via `browser_fetch_webpage` first.

**Parameters:**

- `url` (string, required) - The URL of the page (must match a previously fetched page)
- `direction` (string, optional) - Direction to scroll: `up`, `down`, `left`, `right`. Use with `amount`.
- `amount` (number, optional, default: `500`) - Pixels to scroll in the specified direction (~half a viewport)
- `selector` (string, optional) - CSS selector of element to scroll into view. Ignores direction/amount.
- `x` (number, optional) - Absolute horizontal scroll position. Use with `y`.
- `y` (number, optional) - Absolute vertical scroll position. Use with `x`.

**Examples:**

```javascript
// Scroll down by 500px (default)
{ url: "https://example.com", direction: "down" }

// Scroll down by 1000px
{ url: "https://example.com", direction: "down", amount: 1000 }

// Scroll an element into view
{ url: "https://example.com", selector: "#footer" }

// Scroll to specific position
{ url: "https://example.com", x: 0, y: 2000 }

// Scroll to top of page
{ url: "https://example.com", x: 0, y: 0 }
```

**Returns:** Current scroll position, page dimensions, and viewport size — useful for understanding where you are on the page.

---

### `browser_take_screenshot`

Takes a screenshot of an already-loaded page for visual analysis. **Useful when HTML parsing is insufficient** — for example, pages with charts, images, complex layouts, popups, or visual content that's hard to understand from HTML alone. Returns a PNG image.

**⚠️ Note:** Page must be already loaded via `browser_fetch_webpage` first.

**Parameters:**

- `url` (string, required) - The URL of the page (must match a previously fetched page)
- `fullPage` (boolean, optional, default: `false`) - Capture the full scrollable page instead of just the viewport

**Examples:**

```javascript
// Capture viewport screenshot (default)
{ url: "https://example.com" }

// Capture full scrollable page
{ url: "https://dashboard.example.com", fullPage: true }
```

**Use cases:**

- Visualize page layout when HTML is hard to parse
- Capture charts, graphs, or data visualizations
- Debug popups, modals, or overlays
- Understand visual feedback (highlights, animations)
- See what's blocking an element click

---

### `browser_close_tab`

Closes the browser tab for the given URL's hostname. Removes the page from the tab pool and forces a fresh session on the next visit to that hostname. Useful for clearing authentication state, managing memory, or starting fresh with a domain.

**⚠️ Note:** Uses exact hostname match (`www.example.com` and `example.com` are treated as different tabs).

**Parameters:**

- `url` (string, required) - The URL whose hostname tab should be closed

**Examples:**

```javascript
// Close tab for a domain
{
  url: 'https://example.com';
}

// This will close the tab for portal.azure.com
{
  url: 'https://portal.azure.com/dashboard';
}
```

**Use cases:**

- Clear authentication/session state
- Free up browser memory
- Reset to fresh state before new login

## Microsoft Excel Online Plugin

**Development status:** Cell-write persistence has not passed the native reopen check. `write_cell` remains experimental; use only a dedicated test workbook, not production data.

The enabled `excel` plugin uses standard Excel Online editor controls in the existing signed-in browser. It does not require Copilot, an Office add-in, Microsoft Graph permissions, or an installed desktop version of Excel. First open a workbook with `browser_fetch_webpage`, then use `browser_plugin_info({ plugin: "excel" })` and `browser_plugin_action`.

| Action             | Purpose                                                                           |
| ------------------ | --------------------------------------------------------------------------------- |
| `open_workbook`    | Open a specific workbook and report its editor mode and worksheet tabs            |
| `list_worksheets`  | List exposed worksheet tabs and identify the active worksheet                     |
| `select_worksheet` | Navigate to an existing worksheet by exact name and confirm its active tab        |
| `create_worksheet` | Create a worksheet with a unique `name` and confirm save                          |
| `rename_worksheet` | Rename an existing `sheet` to a unique `name` and confirm save                    |
| `delete_worksheet` | Permanently delete a named sheet with explicit confirmation and confirm save      |
| `read_cell`        | Read one cell's native input or formula without submitting a change               |
| `write_cell`       | Replace one cell's native input, verify the text/formula source, and confirm save |
| `wait_for_save`    | Require a stable saved indicator; fail if persistence cannot be confirmed         |

For example, call `browser_plugin_action({ plugin: "excel", action: "read_cell", params: { sheet: "Sheet1", cell: "B2" } })`. The result contains `sheet`, `cell`, and `input`. Input is the exposed native formula-bar source string, such as `=SUM(A1:A3)`, not the calculated result or formatted display value. Empty cells return `input: ""`. The `sheet` parameter defaults to the active worksheet. Use `list_worksheets` to discover exact names, then `browser_plugin_action({ plugin: "excel", action: "select_worksheet", params: { sheet: "Sheet2" } })` to navigate explicitly. Reads and edits also switch to their requested `sheet` before selecting a cell; unknown names fail without changing sheets. References must identify one A1 cell without a sheet name; rectangular, whole-column, whole-row, named, and multi-area reads are deferred. Hidden worksheet tabs are not enumerated. Reads select the cell without entering editing mode and fail if its formula-bar source is unavailable.

Use the `read_cell` input as `expectedInput` for guarded edits, rather than the displayed result of a formula. For example, `browser_plugin_action({ plugin: "excel", action: "write_cell", params: { sheet: "Sheet1", cell: "B2", input: "=SUM(A1:A3)", expectedInput: "" } })` writes a formula only if B2 is empty. Input follows native Excel interpretation: text, numeric strings, booleans, and formulas starting with `=`; prefix literal text with an apostrophe when needed. An empty input clears one cell without requesting a formatting change. Inputs are limited to 32,767 characters. The action reads the actual cell editor source before and after replacing it, allows Excel's case normalization of formula identifiers while preserving string literals, and requires a stable saved icon before reporting success. The returned `input` is the actual saved source. An unrecognized native input normalization or unavailable save signal is reported as unverified, not as a successful edit; inspect the cell before retrying.

Create a worksheet with `browser_plugin_action({ plugin: "excel", action: "create_worksheet", params: { name: "Quarter 2" } })`, or rename it with `browser_plugin_action({ plugin: "excel", action: "rename_worksheet", params: { sheet: "Quarter 2", name: "Results" } })`. Names must contain 1–31 characters, cannot contain `\ / : ? * [ ]` or control characters, and cannot begin or end with an apostrophe. Exposed existing names are checked case-insensitively. Hidden-name conflicts and other native Excel restrictions are reported rather than bypassed. Creation and renaming preserve other exposed worksheet names and require a confirmed save.

Deletion permanently removes a worksheet and its contents. Only after the user explicitly approves that named sheet's deletion, call `browser_plugin_action({ plugin: "excel", action: "delete_worksheet", params: { sheet: "Results", confirmDelete: true } })`. The action refuses the last visible worksheet and any preexisting dialog. It recognizes the English native sheet-deletion confirmation only; an unexpected or translated confirmation is left for the user to resolve, not accepted blindly. The action confirms removal of the requested tab, preservation of the other exposed tabs, and save before reporting success. Worksheet changes can complete asynchronously, so verification waits up to 30 seconds without repeating the command or confirmation. After an unverified change or timeout, inspect worksheet names and save state before retrying. Partial creation may leave a newly inserted worksheet; it is not automatically deleted.

Supported entry points are HTTPS Excel, SharePoint, OneDrive, and Office Online workbook links. Sign-in, MFA, and consent remain browser interactions for the user. Actions move selection and focus but do not read or overwrite the system clipboard. Run actions sequentially and avoid concurrent human edits, generic browser actions, or other MCPBrowser processes while they execute. Rectangular reads, local `.xlsx` file manipulation, formatting, charts, hiding/unhiding, reordering, and copying worksheets are outside this version's scope.

Run the opt-in browser check with `EXCEL_E2E_URL` set to a dedicated, empty, editable test workbook and `node tests\plugins\excel\excel-e2e.test.js` from the `MCPBrowser` folder. It checks cell source reads, values, formulas, literal text, guarded edits, save, and reload persistence, then clears only its known test inputs. It does not require an add-in or Copilot license and is not included in CI-safe unit tests.

## Microsoft Word Online Plugin

The enabled `word` plugin reads and replaces content in authenticated Word Online documents hosted by SharePoint or OneDrive. Open the document with `browser_fetch_webpage`, then discover or run actions through `browser_plugin_info` and `browser_plugin_action`.

| Action                                                    | Purpose                                                                                     |
| --------------------------------------------------------- | ------------------------------------------------------------------------------------------- |
| `open_document`                                           | Open a document URL, safely promote the SharePoint-hosted editor, and verify edit/view mode |
| `read_document`                                           | Return bounded rendered document text and structural metadata                               |
| `replace_document_text`                                   | Replace the entire document with plain text                                                 |
| `replace_document_html`                                   | Replace the entire document with sanitized rich HTML and a plain-text fallback              |
| `insert_document_text`                                    | Prepend or append plain text without replacing existing content                             |
| `insert_document_html`                                    | Prepend or append sanitized rich HTML without replacing existing content                    |
| `import_markdown`                                         | Import a local Markdown file and local images by absolute file path                         |
| `export_markdown`                                         | Export the complete document to a local Markdown path and sibling image folder              |
| `find_text`                                               | Search the full document with optional case and whole-word matching                         |
| `replace_text`                                            | Surgically replace one occurrence or every occurrence using Word's native document model    |
| `get_document_info`                                       | Read title, mode, word count, rendered layout, and save state                               |
| `get_outline`                                             | Read Word's native heading outline                                                          |
| `read_range`                                              | Navigate to a heading and read rendered paragraph ranges                                    |
| `get_text_context`                                        | Inspect native search context for one occurrence                                            |
| `insert_at`                                               | Insert text before or after an exact occurrence                                             |
| `replace_range` / `delete_range`                          | Replace or delete one anchored occurrence                                                   |
| `format_range`                                            | Apply bold, italic, underline, or strikethrough to anchored text                            |
| `list_tables` / `read_table` / `update_table_cell`        | Inspect and safely update rendered tables                                                   |
| `list_links` / `add_link` / `update_link` / `remove_link` | Inspect and edit rendered hyperlinks                                                        |
| `list_comments` / `add_comment` / `resolve_comment`       | Work with Word comments                                                                     |
| `get_state`                                               | Report editor mode, layout counts, bounded text checks, and Word's save signal              |
| `wait_for_save`                                           | Require stable layout, optional prefix/suffix matches, and Word's confirmed `Saved` state   |
| `close_document`                                          | Confirm save, then close the Word tab                                                       |

Supported entry points include `https://word.cloud.microsoft/`, HTTPS SharePoint/OneDrive Word links, and Word editor hosts under `*.officeapps.live.com`. The plugin uses the existing browser session; complete sign-in, MFA, or consent directly in the browser.

Rich HTML updates remove active content, event handlers, embedded resources, forms, images, and unsafe URL schemes before dispatch. `import_markdown` is the exception for images: it reads supported local image files referenced by the Markdown, validates their type and size, and embeds them through the bounded Word clipboard operation. Remote and data URL images in Markdown input are rejected. Source and verification content is processed in memory, not returned by mutation actions. The plugin does not expose SharePoint WOPI access tokens, cookies, or authorization headers.

Use `import_markdown` with an absolute `sourcePath` and `placement` of `replace`, `start`, or `end`. Large documents are split at Markdown block boundaries rather than being sent through the MCP request. Use `export_markdown` with an absolute `outputPath`; for `D:\docs\guide.md`, extracted images are written to `D:\docs\guide.assets\` with their Word-provided names preserved when available. The action returns paths, counts, and unresolved-image metadata rather than the exported content. Existing Markdown files are not replaced unless `overwrite` is true.

Imports and whole-document text/HTML edits use native keyboard navigation and compare Word's full-document clipboard text with the expected result before reporting success or inserting the next chunk. `replace_text`, `replace_range`, `delete_range`, and their table/anchored-text callers also verify the expected text while retaining unrelated content. A paste event acknowledgement or a Replace button click is not proof of a change. Verification retries transient unavailable clipboard reads, scales its bounded clipboard and polling waits with the expected document size, and normalizes layout whitespace; this is not proof of rich formatting, image fidelity, comment anchors, or persistence. Inspect built-in Normal/Heading styles and rich content separately, then use `wait_for_save`. If full text cannot be copied, these edits refuse to proceed and report the last clipboard-read reason when available.

An unverified mutation reports an unknown outcome rather than claiming the document was unchanged. A partial import identifies the stopped chunk and the number of chunks whose resulting text was verified. Do not automatically repeat or append after an error or MCP timeout: inspect the affected content and save state first. Automatic resume and cross-session operation tracking are not implemented.

Run Word actions sequentially. Within one server process, overlapping Word plugin actions are rejected as busy, including reads that move focus, navigate, or select text. The guard is held until the active action settles, even if its caller times out. Separate MCPBrowser processes, generic browser tools, and human/coauthor input are not coordinated by this guard; avoid editing the same document concurrently.

`read_document` supports `offset` and `maxCharacters` for chunked reading. It reflects Word's currently rendered pages and reports `mayBePartial: true` because Word virtualizes large documents. `wait_for_save` fails rather than assuming persistence when Word's save indicator is unavailable.

For large documents, prefer `find_text` and `replace_text` over reading and rebuilding the file. `replace_text` preserves unaffected content and formatting, supports a 1-based occurrence or `replaceAll`, and can require `expectedMatchCount` so ambiguous or stale edits fail without changing the document.

For “update Word according to Markdown changes,” use targeted replacements for the actual changed text, preferably with `expectedMatchCount: 1`. Do not use `import_markdown` with `placement: replace` unless the user explicitly wants the whole body replaced. There is no automatic Markdown merge or baseline-management workflow. Independent Word edits must not be overwritten just to match the source file; report conflicts. Native targeted edits leave unrelated content in place, but review comments anchored to the changed/deleted text before editing—comment preservation at those anchors is not guaranteed.

Table and link enumeration is limited to currently rendered pages because Word virtualizes large documents. Use `get_outline`, `read_range`, or `find_text` to navigate the relevant area first. Anchored mutations fail when a locator is ambiguous unless an occurrence or expected match count is supplied.

## Developing Actions

Every action uses the shared contract in `src/core/actions.js`: `tool` contains its metadata and schemas, `response` identifies its successful `MCPResponse` type, and `handler` contains the implementation. Callers invoke `execute()`, which rejects handlers that return anything other than an `MCPResponse`. Every `actions/` folder has an `index.js` that exports its complete `ACTIONS` array; registration code consumes that array instead of rebuilding action lists.

Each action module has exactly one public export: its `CoreAction` or `PluginAction` descriptor. The tool schema, response class, and handler remain private and are available through the descriptor's `tool`, `response`, and `handler` properties. Every descriptor also has an immutable `id` equal to `tool.name`, allowing callers and tests to select it from the folder's `ACTIONS` array.

```javascript
export const FETCH_WEBPAGE_ACTION = new CoreAction({
  tool: FETCH_WEBPAGE_TOOL,
  response: FetchPageSuccessResponse,
  handler: fetchPage,
});
```

A core action can opt into the CLI by adding a `cli` object, or an array when one action provides multiple commands. The CLI registry derives its entries from the core `ACTIONS` array, so no separate command registration is required.

Plugin interface version 2 exports a `PluginAction` beside each plugin handler. Existing parameter metadata is converted into an MCP-compatible `inputSchema`, while `name`, `description`, and `params` remain available to plugin discovery:

```javascript
// plugins/example/actions/list-items.js
export async function listItems({ page, params }) {
  return new MyPluginResponse(...);
}

export const listItemsAction = new PluginAction({
  name: 'list_items',
  description: 'List items from the current page',
  params: [{ name: 'limit', type: 'number', required: false, default: 10 }],
  response: MyPluginResponse,
  handler: listItems
});
```

The action folder's `index.js` imports these descriptors into `ACTIONS`. Production modules consume that folder index rather than importing individual action files. Tests may import an individual action module when isolation is useful, but the module still exposes only its descriptor; handler, tool, and response access goes through that object.

Each plugin-level `index.js` has exactly one public export: a `CorePlugin` descriptor containing its manifest, detection function, actions, and information provider. Production code accesses plugins only through the `PLUGINS` array exported by `src/plugins/index.js`; adding or removing an entry there enables or disables that plugin. Only plugin-specific tests import an individual plugin entry point directly.

```javascript
export const EXAMPLE_PLUGIN = new CorePlugin({
  manifest,
  matchesPage,
  actions: ACTIONS,
  getInfo,
});
```

Plugin handlers receive `{ page, params }` and must return the declared response type or another `MCPResponse`, such as `ErrorResponse`. Raw objects are rejected at the action boundary.

## CLI Mode

MCPBrowser can also be used as a **standalone command-line tool**, making it easy to use from shell scripts, CI/CD pipelines, or AI agents that work through shell commands (like GitHub Copilot CLI).

```bash
# Show help
mcpbrowser --help

# Fetch a page (handles auth, SSO, SPAs automatically)
mcpbrowser fetch https://eng.ms/docs/my-page

# Fetch with raw HTML output
mcpbrowser fetch https://github.com --browser chrome --raw

# Take a screenshot
mcpbrowser screenshot https://example.com --output page.png --full-page

# Click an element on a loaded page
mcpbrowser click https://example.com --selector "#login-btn"

# Type into a form field
mcpbrowser type https://example.com --selector "input[name=q]" --text "search query"

# Execute JavaScript
mcpbrowser exec https://example.com --script "document.title"

# Get current HTML of a loaded page
mcpbrowser html https://example.com
```

**CLI vs MCP mode:** When run without arguments, MCPBrowser starts as an MCP server (stdin/stdout JSON-RPC). When run with a subcommand, it executes the command and exits — no MCP protocol needed.

## Configuration (Optional)

Environment variables for advanced setup:

| Variable                   | Description               | Default                            |
| -------------------------- | ------------------------- | ---------------------------------- |
| `CHROME_PATH`              | Path to Chrome/Edge/Brave | Auto-detect                        |
| `CHROME_USER_DATA_DIR`     | Browser profile directory | `%LOCALAPPDATA%/ChromeAuthProfile` |
| `CHROME_REMOTE_DEBUG_PORT` | DevTools port             | `9222`                             |

## Observability & Logging

MCPBrowser logs all operations to help you understand what's happening:

```
[MCPBrowser] browser_fetch_webpage called: url=https://example.com
[MCPBrowser] Tab created: example.com
[MCPBrowser] Navigating to: https://example.com
[MCPBrowser] Navigation complete: https://example.com (1234ms)
[MCPBrowser] SPA detected: React, minimal content (0 chars)
[MCPBrowser] SPA content ready
[MCPBrowser] browser_fetch_webpage completed: https://example.com
```

**Error messages are marked with ❌:**

```
[MCPBrowser] ❌ browser_fetch_webpage failed: net::ERR_NAME_NOT_RESOLVED
[MCPBrowser] ❌ No open page found for example.com
```

Logs go to `stderr` so they don't interfere with MCP protocol on `stdout`.

## Troubleshooting

**Browser doesn't open?**

- Make sure Chrome, Edge, or Brave is installed
- Try setting `CHROME_PATH` explicitly

**Can't connect to browser?**

- Close all Chrome instances and try again
- Check if port 9222 is in use

**Authentication not preserved?**

- Keep the browser tab open (default behavior)
- Use the same domain for related requests

**EALLOWREMOTE error with npm 12 / registry proxies?**

npm 12 defaults to `allow-remote=none`. If your registry or corporate proxy serves package tarballs from a different hostname, npm can refuse the download with `EALLOWREMOTE` and `Fetching packages of type "remote" have been disabled`. The server never starts, so an MCP client such as Microsoft Scout may report that the process exited before completing the initialize handshake.

Current registration examples include the flag below. If an older configuration encounters this error and your organization's policy permits the package's download host, update its command to:

```bash
npx -y --allow-remote=all mcpbrowser@latest
```

In an MCP configuration, keep `"command": "npx"` and change the arguments to:

```json
["-y", "--allow-remote=all", "mcpbrowser@latest"]
```

Restart or reconnect the MCP server after updating its configuration. This option allows remote package URLs for that invocation, including dependencies; it does not change global npm settings. Only use it with trusted download hosts and your organization's approval. If policy prohibits it, ask your registry administrator for an approved configuration instead.

**E401 error with `npx` / private npm registry?**

If your project has a `.npmrc` that points to a private registry (e.g., Azure Artifacts, GitHub Packages, Artifactory), `npx` will try to fetch `mcpbrowser` from that registry instead of npmjs.org and fail with `E401`.

**Fix:** Add `npm_config_registry` to the `env` block in your MCP config:

```json
{
  "mcpServers": {
    "mcpbrowser": {
      "command": "npx",
      "args": ["-y", "--allow-remote=all", "mcpbrowser@latest"],
      "env": {
        "npm_config_registry": "https://registry.npmjs.org"
      }
    }
  }
}
```

**Alternative:** Install globally to skip `npx` entirely:

```bash
npm install -g --allow-remote=all mcpbrowser
```

Then use `"command": "mcpbrowser"` with no `args` in your MCP config.

## Links

- [GitHub](https://github.com/cherchyk/MCPBrowser)
- [npm](https://www.npmjs.com/package/mcpbrowser)
- [Open VSX Registry](https://open-vsx.org/extension/cherchyk/mcpbrowser)
- [VS Code Marketplace](https://marketplace.visualstudio.com/items?itemName=cherchyk.mcpbrowser)
- [Issues](https://github.com/cherchyk/MCPBrowser/issues)

## License

MIT
