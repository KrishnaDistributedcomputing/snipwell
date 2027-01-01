# Feedback: bugs, ideas and general comments

Snipwell is a free, offline Windows 10 and 11 app that captures, annotates and records the screen, reads text from images on your PC, and shares screen content with AI assistants only with your permission.

Snipwell has no telemetry. It does not send usage data, crash reports or anything else from your PC, and it has no account. That means nobody learns about your problem unless you tell us. **GitHub Issues is the way to do that**, and it is the only feedback channel.

**From the app:** open **About & Help** and click **Send feedback**. It opens the GitHub issue chooser in your browser; Snipwell itself sends nothing.

Open an issue here: <https://github.com/KrishnaDistributedcomputing/snipwell/issues>. Choose **New issue** and pick the form that fits.

- [Which form do I use?](#which-form-do-i-use)
- [What to include in a bug report](#what-to-include-in-a-bug-report)
- [Do not share private information](#do-not-share-private-information)
- [How to find each detail](#how-to-find-each-detail)
- [What happens to your issue](#what-happens-to-your-issue)
- [Security problems](#security-problems)

## Which form do I use?

| You want to... | Use | Examples |
| --- | --- | --- |
| Report something that is broken or wrong | **Bug report** | A capture is blank. The assistant gets `APP_NOT_RUNNING`. A prompt never appears |
| Ask for something new or different | **Feature request** | "Let the assistant name the capture", "Add a tool that does X" |
| Say what you think, or ask what something means | **General feedback** | The wording of a prompt is confusing. A guide page is unclear. Something works well |
| Report a security weakness | **Do not use a public issue.** See [SECURITY.md](SECURITY.md#15-reporting-a-vulnerability) | |

The issue forms live in `.github/ISSUE_TEMPLATE/`. Blank issues are turned off so that every report has the details needed to act on it.

Before you open an issue, check [TROUBLESHOOTING.md](TROUBLESHOOTING.md) and the [FAQ](FAQ.md). Many problems have a known fix. Then search the existing issues, and add a comment to a matching one instead of opening a copy.

```mermaid
flowchart TD
    A["You find a problem<br/>or have an idea"] --> B["Check Troubleshooting<br/>and the FAQ"]
    B -->|"still stuck"| C["Open a GitHub issue<br/>and choose a form"]
    C --> D["Triage<br/>read, label, ask questions"]
    D --> E["Fix or plan<br/>written and tested"]
    E --> F["Release<br/>listed in the Changelog"]
    F --> G["You update Snipwell<br/>and confirm it works"]
    D -->|"needs more detail"| C
    class A,B core
    class C warn
    class D,E core
    class F,G safe
    classDef core fill:#E8F1FF,stroke:#2F6FDB,stroke-width:1.5px,color:#0B1F44
    classDef safe fill:#E6F6EC,stroke:#2E8B57,stroke-width:1.5px,color:#0B3D20
    classDef warn fill:#FFF4DB,stroke:#D18A00,stroke-width:1.5px,color:#4A3200
    classDef bad fill:#FDE8E8,stroke:#C73B3B,stroke-width:1.5px,color:#4A0F0F
    classDef ext fill:#F1F1F4,stroke:#6B6B7B,stroke-width:1.5px,color:#222233
```

## What to include in a bug report

A good report lets someone repeat the problem. The bug form asks for these, and you can copy them from this list:

1. **Snipwell version.** For example 1.3.18. See [how to find each detail](#how-to-find-each-detail).
2. **How you installed it.** The installer or the Store (MSIX) package.
3. **Windows version and build.** For example Windows 11 version 24H2, build 26100.
4. **What you did, step by step.** Number the steps. Say which capture mode, hotkey or button you used.
5. **What you expected, and what happened instead.** Quote any message exactly, including error codes such as `CONSENT_DENIED`.
6. **If an AI assistant was involved:**
   - the assistant and its version (for example Claude Desktop, Cursor or VS Code, and the version number),
   - the request you gave it,
   - the tool and the error code it reported,
   - the matching **activity log lines**, with private details removed (see below).
7. **Anything unusual about your PC.** Several monitors, display scaling above 100%, a managed or work PC, a security product that blocks programs.

If you are not sure about something, say so. A partial report is better than none.

## Do not share private information

Screenshots and logs can hold things you do not want to publish. An issue on GitHub is public and may be copied.

**Do not attach screenshots, captures or recordings that contain personal information.** That includes names, email addresses, phone numbers, account or card numbers, passwords or keys, private messages, documents, medical or financial details, and other people's information.

Instead:

- Reproduce the problem with a harmless window, such as a blank Notepad or a test page, and attach a capture of that.
- If you must show the real thing, hide the private parts first (the editor's Blur or Pixelate, or a box drawn over the text) and check the saved image before you upload it.
- Describe the problem in words when a picture is not needed.
- Open the image yourself, at full size, before you post it. Look at the window title bar, the taskbar, notifications and other windows too.

Before you paste **activity log lines**, remove or replace:

- window titles, for example change `"Payroll March - Excel"` to `"<title removed>"`,
- file names and folder names that identify you or a project,
- the assistant's name if it identifies your employer, if you wish.

The activity log never contains images, recognised text or clipboard text, but it can contain window titles and file names, so read it before you share it.

Never post passwords, API keys, recovery codes or licence information. Nobody who helps with Snipwell will ask for them.

## How to find each detail

| Detail | Where to find it |
| --- | --- |
| Snipwell version | In Snipwell, open **About & Help** (the ? at the bottom of the icon bar). Or run `snipwell-mcp.exe --version` in a terminal for the connector's version |
| Installer or Store | Installer: Snipwell is listed in **Settings > Apps > Installed apps** and lives in `%LOCALAPPDATA%\Programs\Snipwell`. Store package: it is installed from the Store and the connector is started with the `snipwell-mcp.exe` command |
| Windows version and build | Press the Windows key, type `winver` and press Enter |
| Assistant and version | In the assistant's own About or Help menu |
| Activity log | In Snipwell, **Settings > AI assistants > View activity log**. Or open `%LOCALAPPDATA%\Snipwell\mcp-audit.log`. Each line is one request. Copy only the lines around the problem |
| Which assistants are connected | Run `snipwell-mcp.exe --status` |
| What is turned on | Ask the assistant to call `get_capabilities` and copy its answer |

A sample activity log line, with the private parts already removed:

```text
{"ts":"2026-12-14T09:15:42-05:00","client":"Claude Desktop","tool":"capture_window","outcome":"denied","detail":"<title removed>","code":"CONSENT_DENIED","consent":"prompt","duration_ms":60012}
```

This line is only an example of the shape. See [SECURITY.md](SECURITY.md#7-the-audit-log) for every field.

## What happens to your issue

1. You open an issue with one of the forms.
2. It is read and labelled. If details are missing, you will be asked for them in a comment.
3. A fix or a plan is made. Fixes are tested before they are released.
4. When a fix ships, it is listed in the [Changelog](../CHANGELOG.md), and the issue is closed with a note.

There is no promised response time.

Feature requests are considered against Snipwell's core promises: it works offline, sends nothing, and only looks at your screen. It never clicks, types or controls other apps. Requests that would break one of these are unlikely to be accepted. Ideas that fit them are welcome. For example, recording and scroll capture for assistants are already planned for 1.4.

## Security problems

Do not describe a security weakness in a public issue. Follow [SECURITY.md](SECURITY.md#15-reporting-a-vulnerability). The issue form chooser also links to it.

## Thank you

Every bug report, idea and comment improves Snipwell. Thank you for taking the time.
