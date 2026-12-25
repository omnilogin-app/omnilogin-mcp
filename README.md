# Omnilogin MCP server

Omnilogin MCP is a browser MCP server built into the Omnilogin desktop app. It lets Claude Code, Codex, Cursor and other MCP clients create browser profiles, set their proxies, open them and work in the pages, all from your own computer.

[Omnilogin](https://www.omnilogin.net) is an antidetect browser for businesses, agencies and teams: each browser profile keeps its own cookies, fingerprint and proxy.

This repository holds setup guides and examples. The server itself ships inside the Omnilogin app, which is not open source.

## Requirements

- Omnilogin on Windows or macOS ([download](https://www.omnilogin.net/download)). There is a free edition ([plans](https://www.omnilogin.net/pricing)).
- Omnilogin open, with **Enable API** turned on in **Preference**.
- An MCP client on the same computer.

## Connect a client

**From the app.** Open **AI Coding** and find your agent in the **AI Agents** block (Claude Desktop, Claude Code, Cursor, ChatGPT Codex, Windsurf, Google Antigravity). If it shows **MCP not installed**, install Omnilogin from its card.

**By URL.** The endpoint is `http://localhost:35353/mcp` (streamable HTTP). You can copy it from **Developer/API**, **MCP endpoint**.

Claude Code:

```bash
claude mcp add --transport http omnilogin http://localhost:35353/mcp
```

Other clients that support MCP over HTTP: add the same URL as an HTTP MCP server.

## Tools

Read from the server in Omnilogin on macOS, December 2026. Ask your client to list the tools for the version you run.

| Group | Tools | What they do |
| --- | --- | --- |
| Profiles and groups | `profile`, `group`, `omni_profile` | List, create, clone, rename, tag and delete profiles; set or turn off a profile's proxy; organise profiles into groups |
| Proxies | `proxy`, `list_ipv6_proxies`, `rotate_ipv6` | Manage saved proxies; list IPv6 proxies and give one a new address |
| Browser | `open_browser`, `close_browser`, `is_browser_active` | Open or close the browser of a profile and connect to it |
| Pages and tabs | `navigate`, `go_back`, `go_forward`, `reload`, `get_url`, `get_title`, `tab`, `list_frames` | Move between pages and tabs |
| Interaction | `element`, `input`, `accept_dialog`, `dismiss_dialog` | Click, fill, select, scroll, drag, upload files, type and press keys |
| Reading a page | `dom`, `screenshot`, `find_image_on_page` | Read text, markdown or the accessibility tree; take screenshots |
| Waiting | `wait_for_selector`, `wait_for_url`, `wait_for_timeout` | Wait until a page is ready |
| Cookies and storage | `get_cookies`, `set_cookies`, `clear_cookies`, `get_storage_state` | Read, set or clear the cookies of a profile |
| JavaScript | `evaluate`, `evaluate_element`, `evaluate_all_elements` | Run JavaScript in the page |
| Workflows and AI apps | `start_workflow`, `stop_workflow`, `stop_all_workflows`, `get_task_status`, `list_ai_apps`, `run_ai_app`, `stop_ai_app` | Run automations you built in Omnilogin |
| Other | `omni_http`, `omni_sheets`, `omni_file` and more | Send HTTP requests through a profile's proxy, work with Google Sheets, read and write local files |

## Example requests

- "Create 3 profiles in a new group called Client A and open them."
- "Open the profile Staging DE, go to our staging site, and tell me whether the price shows in euros."
- "Clone the profile QA Base twice and set a different saved proxy on each copy."
- "Take a screenshot of our pricing page in each profile of the group QA, then close them."

## Security

- The server runs on your computer. **Allow remote control** is off by default, so other machines cannot reach it.
- Turning off **Enable API** stops both the REST API and the MCP server.
- Connected agents get broad access: they can delete profiles, read cookies of signed-in profiles, run JavaScript and read or write local files. Connect only agents you trust and keep tool approval on in your client.
- Web pages can contain text written to mislead an agent. Be careful when an agent works on unknown pages in a profile that is signed in to important accounts.

## Links

- [Browser MCP guide](https://www.omnilogin.net/ai/mcp)
- [Local API](https://www.omnilogin.net/features/api)
- [Documentation](https://docs.omnilogin.net)
