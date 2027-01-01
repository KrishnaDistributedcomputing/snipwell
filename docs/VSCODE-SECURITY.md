# Security configuration for VS Code and Visual Studio

Snipwell is a free, offline Windows 10 and 11 app that captures, annotates and records the screen, reads text from images on your PC, and shares screen content with AI assistants only with your permission.

This page explains how to set up VS Code and Visual Studio 2022 so that AI assistants use Snipwell safely, and how the editors' controls work together with Snipwell's own controls. It is written for individual developers and for administrators who manage developer machines.

Setting names were checked against the VS Code documentation and the VS Code policy list on 14 December 2026. VS Code changes quickly; where a name or behaviour depends on the version, the version is stated. The extension covered here is **Snipwell for VS Code 0.2.3**, used with the Snipwell app 1.3.19.

## Contents

1. [Layers of protection](#1-layers-of-protection)
2. [Workspace Trust and Restricted Mode](#2-workspace-trust-and-restricted-mode)
3. [MCP server trust and approval prompts](#3-mcp-server-trust-and-approval-prompts)
4. [Keep tool auto-approve off](#4-keep-tool-auto-approve-off)
5. [Restrict which MCP servers can run](#5-restrict-which-mcp-servers-can-run)
6. [Snipwell extension settings](#6-snipwell-extension-settings)
7. [Snipwell's own controls](#7-snipwells-own-controls)
8. [Visual Studio 2022](#8-visual-studio-2022)
9. [Recommended settings](#9-recommended-settings)
10. [Checklist](#10-checklist)
11. [References](#11-references)

## 1. Layers of protection

A capture request passes several independent checks. Turning one off does not turn the others off.

```mermaid
flowchart TD
    R["Repository or workspace"] --> WT{"Workspace trusted?"}
    WT -->|"no: Restricted Mode"| RM["Workspace MCP servers don't start;<br/>extension: no MCP registration,<br/>spec writes off"]
    WT -->|yes| POL{"Organisation policy allows<br/>MCP servers and this server?"}
    POL -->|no| BLK["Server blocked"]
    POL -->|yes| MT{"MCP server trusted<br/>by the user?"}
    MT -->|no| NS["Server not started"]
    MT -->|yes| TOOL["Assistant wants to call a tool"]
    TOOL --> AP{"Tool approved?<br/>(auto-approve off: you confirm)"}
    AP -->|no| STOP["Tool not run"]
    AP -->|yes| SN["Snipwell connector:<br/>policy, on/off switch, tool switches, rate limits"]
    SN --> CO{"Snipwell consent prompt"}
    CO -->|Deny or timeout| DEN["Nothing captured"]
    CO -->|Allow| CAP["Capture, sandboxed to the captures folder,<br/>written to the audit log"]
```

| Layer | Who controls it | Where |
| --- | --- | --- |
| Workspace Trust | You, per folder | VS Code |
| MCP server access and allow lists | Organisation (policy) or you | VS Code settings and policies |
| MCP server trust | You | VS Code prompt |
| Tool approval | You, per tool call | VS Code / Visual Studio chat |
| Access switch, consent, sandbox, rate limits, audit log | You in Snipwell; IT by policy | Snipwell |

## 2. Workspace Trust and Restricted Mode

**What it is.** When you open a folder, VS Code asks whether you trust its authors. If you choose not to, the folder opens in **Restricted Mode**: features that could run code from the folder are limited. Related settings:

| Setting | Effect |
| --- | --- |
| `security.workspace.trust.enabled` | Turns the Workspace Trust feature on or off (default on). Leave it on. |
| `security.workspace.trust.startupPrompt` | When the trust prompt appears for new folders. |
| `security.workspace.trust.untrustedFiles` | What happens when you open a file from outside a trusted folder. |
| `security.workspace.trust.emptyWindow` | Whether an empty window is trusted. |
| `extensions.supportUntrustedWorkspaces` | Lets you override, per extension, whether it runs in Restricted Mode. Do not override Snipwell's declaration unless you understand the effect. |

**What the Snipwell extension does in an untrusted workspace.** Since 0.2.2 the extension declares limited support:

```json
"capabilities": {
  "untrustedWorkspaces": {
    "supported": "limited",
    "description": "In Restricted Mode, Snipwell is not offered as an MCP server and the spec commands that add, change, rename, delete or insert files are turned off. Browsing, preview, hover and diagnostics keep working.",
    "restrictedConfigurations": ["snipwell.specAssetsFolder", "snipwell.specIndexFile"]
  }
}
```

| Feature | Trusted workspace | Restricted Mode |
| --- | --- | --- |
| Offer Snipwell as an MCP server to VS Code | Yes, if Snipwell is installed (and only when trusted) | No. It is registered as soon as you trust the workspace. |
| Add capture to spec, edit metadata, rename id, delete, insert reference, generate figure index | Yes | Turned off; the command shows a note |
| Spec images panel, preview, hover, completion, Go to Definition, diagnostics, help | Yes | Yes (read-only) |
| Find Snipwell spec images (Copilot tool) | Yes | Yes (read-only) |
| Status bar, check status, open captures folder, show activity log | Yes | Yes (read-only) |
| `snipwell.specAssetsFolder`, `snipwell.specIndexFile` set by the workspace | Used | Workspace values ignored; user values used |

```mermaid
stateDiagram-v2
    [*] --> Restricted: folder opened, not trusted
    Restricted --> Restricted: browse, hover, preview, diagnostics
    Restricted --> Trusted: you choose "Trust"
    Trusted --> Trusted: MCP registration on,<br/>spec write commands on
    note right of Restricted
        MCP registration off
        spec write commands off
    end note
```

**Why this matters.** A repository can contain a `.vscode/mcp.json` or `.mcp.json` that starts programs. VS Code's documentation says that workspace MCP configurations inherit Workspace Trust, and that Restricted Mode prevents these servers from starting. Review such files before you trust a repository. Snipwell itself never runs a program named by the workspace: the connector path comes from the installed Snipwell, or from `snipwell.mcpPath`, which a workspace cannot set.

## 3. MCP server trust and approval prompts

These are separate decisions:

- **Trust** decides whether an MCP server may start.
- **Tool availability** decides which of its tools the assistant may use (the tools list in the chat input).
- **Approval** decides whether an individual tool call runs.

According to the VS Code documentation on managing MCP servers:

- Workspace `.vscode/mcp.json` and `.mcp.json` configurations inherit Workspace Trust. In a trusted workspace they can start without a separate MCP trust prompt, including after configuration changes. So review MCP configuration **before** trusting a repository.
- Non-workspace sources (for example your user `mcp.json`, or a server offered by an extension) can use a separate trust decision and might prompt on first start or after a configuration change. Review the configuration linked from the prompt. If you do not trust it, continue without that server.
- **MCP: Reset Trust** resets the separate editor-managed MCP trust decisions. It does not reset Workspace Trust or tool approvals.

`chat.mcp.autostart` (experimental) controls whether VS Code starts servers when you send a chat message: `never`, `onlyNew`, or `newAndOutdated` (default). Setting it to `never` does not stop the Copilot harness from starting its own configured servers; to stop a server, disable it.

**For Snipwell:** when the trust prompt names "Snipwell", check that it starts `snipwell-mcp.exe` from your Snipwell installation, with no arguments.

```mermaid
sequenceDiagram
    autonumber
    participant VS as VS Code
    participant You
    participant M as MCP server
    VS->>You: Trust this MCP server? (non-workspace sources)
    You-->>VS: Trust
    VS->>M: Start over stdio
    M-->>VS: Tool list
    VS->>You: Copilot wants to use tool X: Allow?
    You-->>VS: Allow (once) or skip
    VS->>M: Call tool X
```

## 4. Keep tool auto-approve off

Global auto-approve lets the agent run every tool without asking you. VS Code's own description calls it "YOLO mode", says it is extremely dangerous and never recommended.

**The current setting is `chat.tools.global.autoApprove`** (default `false`). The older name `chat.tools.autoApprove` was renamed in VS Code 1.104 (August 2025) without automatic migration. VS Code 1.150 on the test machine no longer registers `chat.tools.autoApprove`. Keep the global setting `false`.

Related settings:

| Setting | Effect |
| --- | --- |
| `chat.tools.global.autoApprove` | Global auto-approve for all tools in all workspaces. Keep `false`. |
| `chat.tools.eligibleForAutoApproval` | Per tool: set a tool to `false` so it always asks for confirmation and never offers auto-approval. |
| `chat.tools.terminal.autoApprove` | Rules for auto-approving terminal commands. Not used by Snipwell, but review it. |
| `chat.extensionTools.enabled` | Enables tools contributed by third-party extensions. The Snipwell spec tool is one of these. They are also disabled when your organisation disables MCP. |

**Per-tool confirmations.** When a tool asks for confirmation, choose the narrowest option, usually allowing it once. Avoid options that allow a tool for the session or always, especially for Snipwell tools that change files (`update_capture`, `delete_capture`, `copy_to_clipboard`), which are off by default in Snipwell anyway. A VS Code confirmation never replaces Snipwell's own consent prompt: even an approved tool call still asks you inside Snipwell before a capture.

To force confirmation for particular tools, for example:

```json
{
  "chat.tools.global.autoApprove": false,
  "chat.tools.eligibleForAutoApproval": {
    "snipwell_findSpecImages": true
  }
}
```

The spec images tool only reads your workspace, so leaving it eligible is reasonable. To make any Snipwell capture tool always ask in VS Code, add its tool name with `false`. The exact tool identifiers VS Code uses for MCP tools in this setting were not confirmed for every version; check the tool's confirmation dropdown, which offers an option to always ask.

## 5. Restrict which MCP servers can run

Organisations can control MCP servers with VS Code policies (Windows registry under `Software\Policies\Microsoft\VSCode`, or Intune, Group Policy or a policy file):

| Policy | Setting | Since | Effect |
| --- | --- | --- | --- |
| `ChatMCP` | `chat.mcp.access` | 1.99 | `none`: no access to MCP servers. `registry`: only servers listed in the registry VS Code is connected to. `all`: any installed MCP server (default). |
| `ChatAllowedMcpServers` | `chat.mcp.allowedServers` | 1.130 | Allow list. Only matching servers may be installed or run. |
| `ChatDeniedMcpServers` | `chat.mcp.deniedServers` | 1.130 | Deny list. Deny rules always win. |
| `ChatAllowManagedMcpServersOnly` | `chat.mcp.allowManagedServersOnly` | 1.132 | Use only the enterprise-managed MCP allow list. |
| `ChatAgentExtensionTools` | `chat.extensionTools.enabled` | 1.99 | Third-party extension tools. |
| `ChatToolsAutoApprove` | `chat.tools.global.autoApprove` | 1.99 | Global auto-approve. Set it off by policy. |
| `ChatToolsEligibleForAutoApproval` | `chat.tools.eligibleForAutoApproval` | 1.107 | Per-tool eligibility for auto-approval. |

Copilot enterprise-managed settings also have `allowedMcpServers` and `deniedMcpServers`. Each rule matches by `serverUrl`, `serverCommand` (the exact command and arguments) or `serverName`. Prefer command rules. From VS Code 1.145, an enterprise-managed allow list takes precedence over registry-only access for editor-managed MCP servers. An empty allow list blocks all servers.

**Example: allow only Snipwell as a local server, through managed settings**

```json
{
  "allowedMcpServers": [
    { "serverName": "snipwell" },
    { "serverCommand": "snipwell-mcp.exe" }
  ]
}
```

**Example: registry policy that turns global auto-approve off**

```reg
Windows Registry Editor Version 5.00

[HKEY_LOCAL_MACHINE\SOFTWARE\Policies\Microsoft\VSCode]
"ChatToolsAutoApprove"=dword:00000000
```

For the Store install the connector command is `snipwell-mcp.exe`; for the installer it is the full path `%LOCALAPPDATA%\Programs\Snipwell\snipwell-mcp.exe`, which differs per user. Name-based rules are easy to write but, as the documentation notes, the name does not verify the command. Test your rules on a pilot machine: the exact matching of full paths with user names was not verified here.

```mermaid
flowchart TD
    S["An MCP server wants to run"] --> A{"chat.mcp.access = none?"}
    A -->|yes| X["Blocked"]
    A -->|no| D{"Matches a deny rule?"}
    D -->|yes| X
    D -->|no| L{"Allow list set?"}
    L -->|no| R{"registry-only access?"}
    R -->|"yes, not in registry"| X
    R -->|no| OK["May run, subject to trust"]
    L -->|yes| M{"Matches the allow list?"}
    M -->|yes| OK
    M -->|no| X
```

## 6. Snipwell extension settings

| Setting | Default | Security note |
| --- | --- | --- |
| `snipwell.mcpPath` | empty | Full path to `snipwell-mcp.exe`. Machine scope, so a workspace cannot set it. The file must be named `snipwell-mcp.exe`. Leave empty unless Snipwell is installed somewhere unusual. |
| `snipwell.specAssetsFolder` | `specs/assets` | Must be inside the workspace. Workspace value ignored in Restricted Mode. |
| `snipwell.specIndexFile` | `specs/figures.md` | Workspace value ignored in Restricted Mode. |
| `snipwell.specDiagnostics` | on | Warns about broken references. |
| `snipwell.showStatusBar` | on | Shows whether AI access is on, off or blocked by IT. Read-only. |
| `snipwell.notifyIfNotInstalled` | on | Notification when Snipwell is not found. |

The extension makes no network calls, has no telemetry, never captures the screen, and reads Snipwell's settings and audit log without writing to them.

## 7. Snipwell's own controls

These apply no matter which editor or assistant is used.

| Control | What it does |
| --- | --- |
| **Off by default** | **Settings > AI assistants > Let AI assistants use Snipwell** must be on. Otherwise every tool returns `ACCESS_OFF`. |
| **Consent prompt** | Before each capture: **Allow once**, **Allow for this session**, or **Deny** (default). Unanswered prompts are denied after 60 seconds (`CONSENT_DENIED`). |
| **Permission switches** | Clipboard, recycling captures the assistant made, and changing your own captures are off by default and ask every time when on. |
| **Sandbox** | Assistants can name image files only inside the captures folder. Paths outside, UNC paths, other file types and files over 64 MB are refused. |
| **Rate limits** | Per connection, per minute: 60 calls, 12 captures, 30 edits, 20 exports, 10 deletes, 6 clipboard, 6 open in Snipwell by default. Over the limit returns `RATE_LIMITED`. |
| **Audit log** | Every request and outcome in `%LOCALAPPDATA%\Snipwell\mcp-audit.log`. View it with **Settings > AI assistants > View activity log** or **Snipwell: Show assistant activity log**. |
| **stdio only** | The connector opens no network port. Snipwell has no telemetry. |
| **Tray icon** | Shows while an assistant is connected; right-click to revoke session permissions or disconnect. |

**Administrator policies** (DWORD unless noted), read from `SOFTWARE\Policies\Snipwell` or `SOFTWARE\Policies\Flick`, under HKLM or HKCU:

| Policy | Effect |
| --- | --- |
| `DisableAiAssistants` = 1 | Turns the connector off for everyone. Every tool returns `POLICY_BLOCKED`. |
| `AllowCreate`, `AllowOpenInApp`, `AllowClipboardWrite`, `AllowDeleteOwnCaptures`, `AllowModifyUserCaptures` | Force a permission switch on (1) or off (0). |
| `AllowedTools` (string) | Only these tools work. |
| `DisabledTools` (string) | These tools do not work. |

A policy always wins over the user's switch. See the [Administrator guide](ADMIN-GUIDE.md) and [Security](SECURITY.md).

```mermaid
flowchart LR
    IT["IT policy<br/>DisableAiAssistants, AllowedTools, ..."] --> SN["Snipwell connector"]
    U["User switches<br/>Settings > AI assistants"] --> SN
    SN --> C["Consent prompt"]
    C --> SB["Sandbox and rate limits"]
    SB --> L["Audit log"]
```

## 8. Visual Studio 2022

Visual Studio 2022 version 17.14 (latest servicing release recommended) and Visual Studio 2026 support MCP servers in Copilot agent mode. There is no Snipwell extension for Visual Studio; configure Snipwell as an MCP server.

**Where the configuration lives.** Visual Studio reads these, in this order:

1. `%USERPROFILE%\.mcp.json`: all solutions for this user.
2. `<solution>\.vs\mcp.json`: this user, this solution.
3. `<solution>\.mcp.json`: repository, can be in source control.
4. `<solution>\.vscode\mcp.json`
5. `<solution>\.cursor\mcp.json`

Use the user-level file for Snipwell, so a repository you clone cannot bring its own Snipwell entry.

```json
{
  "servers": {
    "snipwell": {
      "type": "stdio",
      "command": "C:\\Users\\you\\AppData\\Local\\Programs\\Snipwell\\snipwell-mcp.exe"
    }
  }
}
```

**Enabling tools.** When a server is enabled, its tools are disabled by default in Visual Studio, and you enable them manually in the tools list. Enable only the Snipwell tools you need.

**Tool confirmation.** When Copilot invokes a tool, it asks for confirmation. The **Allow** (or **Confirm**) dropdown can automatically confirm that tool for the current session, the current solution, or all future invocations. Prefer allowing once. Reset stored confirmations in **Tools > Options > GitHub > Copilot > Tools**.

**Trust dialog for updated servers.** Visual Studio 2026 version 18.7 and later ask you to trust an MCP server again when it changed since last use (**Accept**, **Always Trust**, **Reject**), with a setting **Show trust dialog before running tools from an updated MCP server** under **Tools > Options > GitHub > Copilot**. This is not available in Visual Studio 2022, so review `.mcp.json` changes yourself.

**Organisation policy.** Visual Studio respects MCP server allow lists set by organisation administrators through GitHub. If a server is not allowed, Visual Studio shows an error saying the organisation's policy does not allow it.

Snipwell's own consent prompt, switches, sandbox, rate limits, audit log and policies apply in Visual Studio exactly as in VS Code.

```mermaid
flowchart TD
    F["%USERPROFILE%\.mcp.json<br/>snipwell entry"] --> VS["Visual Studio 2022 17.14+<br/>Copilot Agent mode"]
    VS --> ORG{"GitHub organisation<br/>allow list permits it?"}
    ORG -->|no| X["Error: not allowed by policy"]
    ORG -->|yes| EN{"Tools enabled<br/>by the user?"}
    EN -->|no| N["Tools unavailable"]
    EN -->|yes| CF{"Tool confirmation:<br/>Allow?"}
    CF -->|no| N
    CF -->|yes| SW["snipwell-mcp.exe:<br/>Snipwell policy, switch, consent"]
```

## 9. Recommended settings

**Individual developer: user `settings.json`**

```json
{
  "security.workspace.trust.enabled": true,
  "chat.tools.global.autoApprove": false,
  "snipwell.showStatusBar": true,
  "snipwell.specDiagnostics": true
}
```

**Team repository: `.vscode/settings.json`** (settings a workspace may define; review it like any committed file)

```json
{
  "snipwell.specAssetsFolder": "specs/assets",
  "snipwell.specIndexFile": "specs/figures.md",
  "snipwell.specDiagnostics": true
}
```

Do not put `"chat.tools.global.autoApprove": true` in a repository. `snipwell.mcpPath` is machine scope and cannot be set here.

**Organisation: recommended baseline**

- VS Code policy `ChatToolsAutoApprove` = disabled.
- Allow only approved MCP servers with `ChatAllowedMcpServers`, or a managed `allowedMcpServers` list with a `serverCommand` rule for Snipwell; or set `ChatMCP` to `registry` if you run a registry.
- If AI assistants must not capture screens at all, set Snipwell's `DisableAiAssistants` = 1. To allow captures but not changes, set the `Allow*` policies and `DisabledTools` as needed.
- Keep Workspace Trust enabled.
- Collect the Snipwell audit log as described in the [Administrator guide](ADMIN-GUIDE.md#7-collecting-the-audit-log).

## 10. Checklist

- [ ] Workspace Trust is enabled, and you review MCP files before trusting a repository.
- [ ] `chat.tools.global.autoApprove` is `false`.
- [ ] You allow tools once rather than always, and reset stored confirmations if unsure.
- [ ] Only MCP servers you recognise are enabled; Snipwell points at your installed `snipwell-mcp.exe`.
- [ ] Snipwell's AI access is on only when you need it, and risky switches stay off.
- [ ] You read the consent prompt before allowing a capture.
- [ ] You check the activity log from time to time.

## 11. References

- VS Code Workspace Trust: https://code.visualstudio.com/docs/editing/workspaces/workspace-trust
- VS Code Workspace Trust extension guide (limited support): https://code.visualstudio.com/api/extension-guides/workspace-trust
- Manage and troubleshoot MCP servers: https://code.visualstudio.com/docs/agents/run/manage-mcp-servers
- Trust and safety for AI agents: https://code.visualstudio.com/docs/agents/concepts/trust-and-safety
- Enterprise policies: https://code.visualstudio.com/docs/enterprise/policies
- Manage AI settings in enterprises: https://code.visualstudio.com/docs/enterprise/ai-settings
- VS Code 1.104 release notes (auto-approve renamed): https://code.visualstudio.com/updates/v1_104
- Visual Studio MCP servers: https://learn.microsoft.com/en-us/visualstudio/ide/mcp-servers?view=vs-2022
- Snipwell: [Security](SECURITY.md), [Administrator guide](ADMIN-GUIDE.md), [New developer guide](NEW-DEVELOPER-GUIDE.md)
