---
source_url: https://code.claude.com/docs/en/mcp#subscribe-to-events-from-an-mcp-server
fetched: 2026-12-20
author: "Anthropic (Claude Code docs)"
title: "Connect Claude Code to tools via MCP: client runtimes, channels, MCP events, and server-side MCP tasks"
lead_from: search
note: "Excerpt of the Claude Code MCP docs page, limited to the sections on the v2 client runtime (MCP protocol revision 2026-07-28), push channels, MCP event subscriptions (public beta, Claude Code v2.1.345+, changelog 2.1.349 on 2026-12-16), tool-call time limits, auto-backgrounding, and MCP tasks."
---

# Connect Claude Code to tools via MCP (excerpt: event-driven and long-running MCP)

### MCP client runtimes

Claude Code connects to MCP servers through one of two client runtimes. The v1 runtime is built on MCP TypeScript SDK 1.x. The v2 runtime is the same code on [MCP TypeScript SDK 2.0](https://ts.sdk.modelcontextprotocol.io/v2/), which adds MCP protocol revision 2026-07-28. The rest of this page applies to both runtimes, except where a section names the v2 runtime.

Claude Code picks a runtime each time you start it and keeps it until you exit. In sessions where it [fetches feature flags](https://code.claude.com/docs/en/env-vars.md#features-that-need-feature-flag-fetching), it uses the v2 runtime on Claude Code v2.1.232 or later.

In the sessions where it doesn't fetch feature flags, Claude Code uses the v2 runtime by default on Claude Code v2.1.274 or later:

* Sessions on Amazon Bedrock, Claude Platform on AWS, Google Cloud's Agent Platform, or Microsoft Foundry, unless a host platform that embeds Claude Code sets [`CLAUDE_CODE_PROVIDER_MANAGED_BY_HOST`](https://code.claude.com/docs/en/env-vars)
* Sessions signed in through a [Claude apps gateway](https://code.claude.com/docs/en/claude-apps-gateway)
* Sessions where you turn off telemetry or feature-flag fetching, for example with `DISABLE_TELEMETRY`

On v2, Claude Code also:

* Asks HTTP, stdio, and claude.ai connector servers whether they support the newer revision and uses it with those that do. That includes the connectors of cloud and [Remote Control](https://code.claude.com/docs/en/remote-control.md) sessions. Claude Code connects to every other server as v1 does.
* Receives `list_changed` notifications from servers on the newer revision over a [stream it holds open](#notification-streams-on-the-v2-runtime).
* Doesn't register a [channel](#push-messages-with-channels) server that connects on the newer revision, because that revision can't carry channel messages.
* Fails an [MCP OAuth sign-in](#authenticate-with-remote-mcp-servers) whose authorization response names an unexpected issuer.
* Sends [MCP OAuth](#authenticate-with-remote-mcp-servers) credentials only to a token endpoint served over HTTPS or at `localhost`, `*.localhost`, `127.0.0.1`, or `::1`. Sign-in fails for a server whose token endpoint uses `http://` anywhere else, such as a device on your local network. See [Refusing to send credentials to non-https token endpoint](https://code.claude.com/docs/en/errors.md#refusing-to-send-credentials-to-non-https-token-endpoint).

Anthropic can keep a specific server on the earlier protocol, or off that stream, with a feature flag Claude Code fetches. To pick the runtime yourself, set [`MCP_SDK_GENERATION`](https://code.claude.com/docs/en/env-vars) to `v1` or `v2`.

To decide whether Claude Code asks servers about the newer revision, set [`MCP_PROTOCOL_NEGOTIATION`](https://code.claude.com/docs/en/env-vars) to `auto` or `legacy`. With that variable unset, Claude Code can skip asking a stdio server for 7 days, for example after the server exits when asked. To have an upgraded server asked sooner, set `auto`.


### Push messages with channels

An MCP server can also push messages directly into your session so Claude can react to external events like CI results, monitoring alerts, or chat messages. See [Channels](https://code.claude.com/docs/en/channels.md) to use an officially supported channel, or [Channels reference](https://code.claude.com/docs/en/channels-reference.md) to build your own.

On the [v2 runtime](#mcp-client-runtimes), a channel server that negotiates MCP protocol revision 2026-07-28 can't deliver channel messages, so Claude Code doesn't register it as a channel. A channel server that doesn't support that revision connects on the earlier handshake and registers as before.

Claude Code asks stdio servers for that revision by default. To keep a stdio channel server on the earlier handshake, set [`MCP_PROTOCOL_NEGOTIATION`](https://code.claude.com/docs/en/env-vars) to `legacy`, which keeps every server on it.

> [!TIP]
>
> Tips:
>
> * Use the `-s` or `--scope` flag to specify where the configuration is stored:
>   * `local` (default): available only to you in the current project
>   * `project`: shared with everyone in the project via the `.mcp.json` file
>   * `user`: available to you across all projects
> * Set environment variables with `-e` or `--env` flags (for example, `-e KEY=value`)
> * The `--transport` and `--header` flags also accept `-t` and `-H` short forms
> * Configure MCP server startup timeout using the `MCP_TIMEOUT` environment variable (for example, `MCP_TIMEOUT=10000 claude` sets a 10-second timeout)
> * Set a per-server tool execution timeout by adding a `timeout` field in milliseconds to that server's `.mcp.json` entry, for example `"timeout": 600000` for ten minutes. This overrides the `MCP_TOOL_TIMEOUT` environment variable for that server only
> * For limits on the size of tool output, see [MCP output limits and warnings](#mcp-output-limits-and-warnings)
> * Use `/mcp` to authenticate with remote servers that require OAuth 2.0 authentication

### Subscribe to events from an MCP server

If a connected server offers MCP events, such as a finished build, Claude can subscribe to one and start working when it arrives.

> [!WARNING]
>
> MCP events are in public beta and may change. If you run into problems, [open an issue](https://github.com/anthropics/claude-code/issues).
>
> Subscribe only to events from servers you trust. An event can contain text that other people wrote to steer Claude, known as [prompt injection](https://code.claude.com/docs/en/security.md#protect-against-prompt-injection), among other risks. Claude can act on an event with your current permissions while you're away.

MCP events require Claude Code v2.1.345 or later. To subscribe to events, use the following setup:

* **Account**: a claude.ai sign-in on a Pro, Max, or Ultra plan
* **Session**: a local, interactive terminal session with [Code Mode](https://code.claude.com/docs/en/code-mode.md) off
* **Connection**: no [LLM gateway](https://code.claude.com/docs/en/llm-gateway), and [feature-flag fetching](https://code.claude.com/docs/en/env-vars.md#features-that-need-feature-flag-fetching) on
* **Model**: one that [supports auto mode](https://code.claude.com/docs/en/permission-modes.md#eliminate-prompts-with-auto-mode)
* **Server**: an HTTP or stdio server on [protocol revision 2026-07-28](#mcp-client-runtimes) that you add to Claude Code, for example with `claude mcp add` or in `.mcp.json`. [claude.ai connectors](#use-mcp-servers-from-claude-ai) aren't supported yet

Claude can't subscribe in some permission modes, such as [`bypassPermissions`](https://code.claude.com/docs/en/permission-modes#skip-all-checks-with-bypasspermissions-mode) and [`dontAsk`](https://code.claude.com/docs/en/permission-modes#allow-only-pre-approved-tools-with-dontask-mode).

To turn events on, start Claude Code from your shell with this variable set:

> [tab] macOS, Linux, WSL
>
> ```bash theme={null}
> CLAUDE_CODE_EXPERIMENTAL_MCP_EVENTS=1 claude
> ```

> [tab] Windows PowerShell
>
> ```powershell theme={null}
> $env:CLAUDE_CODE_EXPERIMENTAL_MCP_EVENTS = "1"
> claude
> ```

Ask Claude which MCP events it can subscribe to. Then name one, such as `Subscribe to build.finished for the main branch`, and approve the permission prompt. If Claude has no tool for events, check the requirements at the start of this section. If you meet them, also set `CLAUDE_CODE_EXPERIMENTAL_CODE_MODE` to `0` to keep Code Mode off, and start a new session.

To stop a subscription, ask Claude to stop it, or run [`/tasks`](https://code.claude.com/docs/en/commands#all-commands), select the subscription, and press `x`. Exiting Claude Code or running `/clear` also ends it. If [Remote Control](https://code.claude.com/docs/en/remote-control.md) is on when you subscribe, the subscription ends after 30 minutes at most.

### Time limits on MCP tool calls

To limit how long an MCP tool call can run, set a value in milliseconds:

* **Per server**: add a `timeout` of at least 1000 to that server's configuration entry. It caps the whole call, even while the server reports progress, and overrides `MCP_TOOL_TIMEOUT`
* **Across servers**: set [`MCP_TOOL_TIMEOUT`](https://code.claude.com/docs/en/env-vars). If the variable is unset, the limit is about 28 hours
* **Idle calls**: set [`CLAUDE_CODE_MCP_TOOL_IDLE_TIMEOUT`](https://code.claude.com/docs/en/env-vars), or use `0` for no idle limit. By default, a call with no response or progress fails after 30 minutes on stdio servers and five minutes on HTTP, SSE, WebSocket, and [claude.ai connector](#use-mcp-servers-from-claude-ai) servers. If you set a longer `timeout` on a server, its calls can stay idle that long. IDE and SDK in-process servers have no idle limit

To give an HTTP, SSE, or claude.ai connector server more than the default 60 seconds to start responding to each request, set [`MCP_TIMEOUT`](https://code.claude.com/docs/en/env-vars) or the server's `timeout` field above `60000`.

### Automatic backgrounding of long tool calls

An MCP tool call in the main conversation that runs past two minutes moves to a background task. Claude keeps working and gets the result when the call ends. In [Code Mode](https://code.claude.com/docs/en/code-mode.md), a call from code waits up to ten minutes before it becomes a background task, so that the code can get the result.

To follow or stop the task, run [`/tasks`](https://code.claude.com/docs/en/commands#all-commands). If you stop it, Claude doesn't get the result, and the server may still finish the work. The task ends when you exit the session. [MCP tasks](#mcp-tasks-that-run-on-the-server) on a remote server keep running.

You can change or turn off automatic backgrounding with these environment variables:

* **Change the threshold**: set [`CLAUDE_CODE_MCP_AUTO_BACKGROUND_MS`](https://code.claude.com/docs/en/env-vars) in milliseconds. If you lower it, calls from code in Code Mode still wait up to ten minutes
* **Turn it off**: set that variable to `0`
* **Turn it off along with [background commands](https://code.claude.com/docs/en/tools-reference.md#background-commands)**: set [`CLAUDE_CODE_DISABLE_BACKGROUND_TASKS`](https://code.claude.com/docs/en/env-vars) to `1`

These calls don't move to the background:

* Calls from [subagents](https://code.claude.com/docs/en/sub-agents.md), except an [MCP task in the cloud](#mcp-tasks-in-the-cloud)
* Calls to IDE servers
* Calls in [non-interactive mode](https://code.claude.com/docs/en/headless.md), unless `CLAUDE_AUTO_BACKGROUND_TASKS` is set to `1`
* Calls with an open [elicitation dialog](#respond-to-mcp-elicitation-requests), until you close it

### MCP tasks that run on the server

An MCP task is a long job, such as a report export or a build, that an MCP server runs itself using the [MCP tasks extension](https://modelcontextprotocol.io/extensions/tasks/overview). In the main conversation, Claude's tool call returns once the server accepts the job, so Claude keeps working unless you [make Claude wait](#make-claude-wait-for-the-result-of-an-mcp-task).

Meanwhile, the footer shows a count such as `1 MCP task`, and Claude Code follows the task by checking its status.

> [!NOTE]
>
> MCP tasks require Claude Code v2.1.304 or later. [What a call needs to become an MCP task](#requirements-for-mcp-tasks) lists the sessions and servers that get them.

#### Stop an MCP task or get its result

To stop a running task, select it in [`/tasks`](https://code.claude.com/docs/en/commands#all-commands) and press `x`, or ask Claude to. Claude Code permanently stops following the task and asks the server to cancel it, though the server may still finish it. Reconnect a disconnected server from `/mcp` first so the cancel request can go out.

When the task ends, a line such as this one appears in the transcript:

```text theme={null}
MCP task <server task id> (<server>/<tool>) completed.
```

Ask Claude for the result. When a [subagent's call](#requirements-for-mcp-tasks) becomes a task in a terminal session, the subagent waits for the result.

#### Answer a question from an MCP task

A running task can open an [elicitation dialog](#respond-to-mcp-elicitation-requests) to ask you for input. If `/tasks` is open, close it to see the dialog.

Unless you've set Claude to [wait for the result](#make-claude-wait-for-the-result-of-an-mcp-task), press `Esc` in the dialog to answer later. To reopen the question, run `/tasks`, open the task's details, and press `Enter`. Answering later requires Claude Code v2.1.324 or later.

Outside an interactive terminal session, check whether you can answer, because some sessions cancel the task:

* **[`claude -p`](https://code.claude.com/docs/en/headless) runs and Agent SDK sessions**: Claude Code asks the server to cancel the task, without running your [`Elicitation` hooks](https://code.claude.com/docs/en/hooks#elicitation) or calling the Agent SDK's `onElicitation` callback
* **VS Code and local desktop app sessions**: see [MCP tasks in VS Code and the desktop app](#mcp-tasks-in-vs-code-and-desktop)
* **Cloud sessions and claude.ai chats**: see [Answer an MCP task's question in the cloud](#mcp-task-questions-in-the-cloud)

#### Exit, clear, or resume while an MCP task runs

This table shows what happens to a running task when you leave, background, or return to a session:

| Situation | What happens to the task | What you can do |
| - | - | - |
| You run `/clear` or `/branch`, or `/resume` another session that isn't [running in the background](https://code.claude.com/docs/en/sessions.md#resume-a-running-background-session) | While Claude Code stays open, the result arrives in your current conversation | After an exit, `claude --resume` the session the task started in |
| You exit Claude Code without backgrounding the session | A remote server's task keeps running | Stop it in `/tasks` first, or resume the same session later |
| You [background the session](https://code.claude.com/docs/en/agent-view.md#send-the-session-to-the-background) and haven't [made Claude wait](#make-claude-wait-for-the-result-of-an-mcp-task) | A task started in the current main conversation moves to the background session if its server is remote, with no `headers` or [`headersHelper`](#use-dynamic-headers-for-custom-authentication) configured. Requires Claude Code v2.1.330 or later | If the task moved, [attach to the background session](https://code.claude.com/docs/en/agent-view.md#attach-to-a-session) and ask Claude for the result |
| You return interactively to the session that has the task and isn't running in the background: `claude --resume`, `claude --continue`, or `/resume` | Once the server connects, Claude Code follows the task again, and Claude gets the result if it finished meanwhile and the server still knows it | Keep the server's name and connection settings unchanged |
| You start a new session, use `--fork-session`, or resume in a one-shot `claude -p "<prompt>"` run | That session or run doesn't follow the task | Attach to the session that has the task, or resume that session interactively or with `--input-format stream-json` |

If an MCP task runs on a stdio server, let it finish or stop it in `/tasks` before you exit, unless the server's documentation says tasks continue after it stops. A stdio server's process stops when Claude Code exits.

#### What a call needs to become an MCP task

For the cloud, see [MCP tasks in cloud sessions and claude.ai chats](#mcp-tasks-in-the-cloud). Elsewhere, a tool call can become an MCP task only when it meets all of these conditions, and the server still decides on each call whether to start one:

* The server supports tasks and is an HTTP, stdio, or claude.ai connector server connected on [protocol revision 2026-07-28](#mcp-client-runtimes)
* Anthropic has turned MCP tasks on for your kind of session:
  * Terminal CLI sessions, [Agent SDK](https://code.claude.com/docs/en/agent-sdk/overview.md) sessions, and [GitHub Actions](https://code.claude.com/docs/en/github-actions.md) runs have them on v2.1.304 or later
  * For the VS Code extension and local sessions in the desktop app, see [MCP tasks in VS Code and the desktop app](#mcp-tasks-in-vs-code-and-desktop)
* If [feature-flag fetching is off](https://code.claude.com/docs/en/env-vars.md#features-that-need-feature-flag-fetching), for example on Amazon Bedrock or with telemetry turned off, you need an interactive terminal session on Claude Code v2.1.317 or later
* The call comes from one of these:
  * The main conversation
  * A non-[fork](https://code.claude.com/docs/en/sub-agents.md#fork-the-current-conversation) [subagent](https://code.claude.com/docs/en/sub-agents.md) that the main conversation started, in an interactive terminal session that [fetches feature flags](https://code.claude.com/docs/en/env-vars.md#features-that-need-feature-flag-fetching), on v2.1.331 or later. The server can't be one [defined in the subagent's own file](https://code.claude.com/docs/en/sub-agents.md#scope-mcp-servers-to-a-subagent)
* Either the session is interactive, or an [Agent SDK](https://code.claude.com/docs/en/agent-sdk/overview.md) session or a `claude -p` run reading `--input-format stream-json` has:
  * [`CLAUDE_AUTO_BACKGROUND_TASKS`](https://code.claude.com/docs/en/env-vars) at `1`
  * `CLAUDE_CODE_DISABLE_MCP_TASK_BACKGROUND` not `1`
  * `CLAUDE_CODE_MCP_AUTO_BACKGROUND_MS` not `0`

To get a task's result in an Agent SDK or stream-json session, keep the session's input open [until the task ends](https://code.claude.com/docs/en/headless.md#mcp-work-when-a-non-interactive-run-ends).

#### MCP tasks in VS Code and the desktop app

MCP tasks can work in the [VS Code extension](https://code.claude.com/docs/en/vs-code.md) and in local [desktop app](https://code.claude.com/docs/en/desktop.md) sessions. In both, you need Claude Code v2.1.331 or later and a session that [fetches feature flags](https://code.claude.com/docs/en/env-vars.md#features-that-need-feature-flag-fetching). For a [claude.ai connector](#use-mcp-servers-from-claude-ai) in the desktop app, you also need [Claude Desktop v18.57950.2 or later](https://code.claude.com/docs/en/desktop.md#check-your-version).

If a claude.ai connector's task asks a question in a local desktop app session, answer on the card that appears. If that session can't show the question at all, the app asks the connector's server to cancel the task.

Use a terminal session in these cases:

* **Server from `claude_desktop_config.json`**: it doesn't get tasks, so [add it to the CLI](#installing-mcp-servers) first
* **Task that asks questions, except a claude.ai connector's task in the desktop app**: unless you set an [`Elicitation` hook](https://code.claude.com/docs/en/hooks#elicitation) that accepts the request, Claude Code asks the server to cancel the task if you decline or if no form or prompt opens. You can answer without a terminal in these cases:
  * **VS Code**: a form can open on Claude Code v2.1.346 or later
  * **Desktop app**: a prompt can open if the task asks while Claude is still replying to your message

Once the server accepts the job, you can see or stop the task in VS Code's [`/tasks`](https://code.claude.com/docs/en/vs-code-guide#monitor-background-processes) or the desktop app's [**Background tasks** pane](https://code.claude.com/docs/en/desktop.md#watch-background-tasks). If no row appears while Claude waits on the call, or the tool fails, check these causes:

* **`CLAUDE_CODE_MCP_AUTO_BACKGROUND_MS` at `0` or `CLAUDE_CODE_DISABLE_MCP_TASK_BACKGROUND` at `1`**: remove it, for example from `env` in [`settings.json`](https://code.claude.com/docs/en/settings), and start a new session
* **Claude Code earlier than v2.1.331**: check the version in [VS Code](https://code.claude.com/docs/en/vs-code-troubleshooting.md#a-button-or-command-is-missing) or the [desktop app](https://code.claude.com/docs/en/desktop.md#claude-code-version-in-the-code-tab), then update the extension or app and start a new session. If the latest update still carries an earlier version, use a terminal session until an update brings v2.1.331 or later.
* **First session after an update**: MCP tasks [can be missing in that session](https://code.claude.com/docs/en/env-vars.md#first-session-after-an-install-or-upgrade), so start another one

If the call still doesn't become a task after these checks, use a terminal session. If it doesn't become one there either, see [What a call needs to become an MCP task](#requirements-for-mcp-tasks).

#### MCP tasks in cloud sessions and claude.ai chats

MCP tasks work in the cloud with [claude.ai connectors](#use-mcp-servers-from-claude-ai) that support them on [protocol revision 2026-07-28](#mcp-client-runtimes). Tool calls can become tasks in these places:

* [Cloud sessions](https://code.claude.com/docs/en/claude-code-on-the-web.md) you start yourself in Anthropic-hosted environments
* Claude Code's [cloud scheduled tasks](https://code.claude.com/docs/en/routines.md) that you create yourself and run in Anthropic-hosted environments
* New sessions that you start with the **Cowork** option in the message box and that [run in the cloud](https://support.claude.com/en/articles/15811196-what-to-expect-with-claude-cowork-in-the-cloud)
* New chats in the [unified Claude experience](https://support.claude.com/en/articles/16761823-claude-cowork-and-chat-are-one-claude) on Pro, Max, Ultra, Team, and Enterprise plans

Not every existing chat has tasks. If a tool that works only as a task fails in a chat or Cowork session, try a new one. If it also fails in the new chat or session, run the tool from a terminal session.

Only some accounts get MCP tasks in these other places:

* New chats in the unified Claude experience on the Free plan
* [Recurring work that you schedule](https://support.claude.com/en/articles/13854387-schedule-recurring-tasks-in-cowork) from a chat or from Cowork

You can't turn MCP tasks on for your account in a setting. If a tool that works only as a task fails in one of those places, run it from a terminal session on a paid plan.

In cloud sessions, servers from `.mcp.json` or a plugin get no tasks, so a tool that works only as a task returns the server's error. Add a remote server as a connector instead.

Expect calls without tasks in cases such as these, and run a tool that needs tasks from a terminal session:

* Incognito chats on Free, Team, and Enterprise plans
* Claude Code's cloud scheduled tasks in [self-hosted environments](https://code.claude.com/docs/en/self-hosted-environments)
* Chats and Cowork sessions in organizations with [HIPAA](https://code.claude.com/docs/en/hipaa-setup.md) or [zero data retention](https://code.claude.com/docs/en/zero-data-retention.md) enabled

In cloud sessions and chats that have tasks, a [subagent](https://code.claude.com/docs/en/sub-agents.md)'s call can become a task too. This needs a subagent that the main conversation started and that isn't a [fork](https://code.claude.com/docs/en/sub-agents.md#fork-the-current-conversation). The subagent gets the result if the task ends within two minutes. For a longer task, [the result](#mcp-task-results-in-the-cloud) goes to the main conversation.

#### Answer an MCP task's question in the cloud

When a task asks you a question in a cloud session or claude.ai chat, select **Allow** if a permission prompt appears, then answer in the form that opens. If the prompt is denied or the form closes before you answer, the task keeps waiting, so ask Claude to show the question again.

You can't answer in the **Cowork** option, in Claude Code's [cloud scheduled tasks](https://code.claude.com/docs/en/routines.md), or in recurring work that you schedule from a chat or from Cowork. If Claude reports there, or in any other session or chat, that the question cancelled the MCP task, start the MCP task again from an interactive terminal session.

#### Check or stop an MCP task in the cloud

To check on or stop a running MCP task, ask Claude in the cloud session or claude.ai chat that started it, for example `stop the export task`. In a claude.ai chat on a computer, you can also hover over the tool call that started the task and select **Stop** if it appears.

The server may still finish the job after either kind of stop, so ask Claude to check the task afterward. If the job still runs, look for a way to cancel it in the server's other tools or in the service that runs it.

#### Get an MCP task's result in the cloud

If a task's result hasn't arrived in a cloud session or chat, send a message so Claude Code checks the task again. You can leave while a task runs. When it completes or fails, Claude usually picks up the result unprompted, even in a session that stopped for inactivity.

These are the next steps when Claude reports a problem with the task:

* **The task was cancelled because it asked you a question**: you [can't answer](#mcp-task-questions-in-the-cloud) in that session or chat, so start the task again from an interactive terminal session
* **Tracking stopped after failed status checks**: the job can still be running, so ask Claude to check it again. If no result follows, ask Claude to find the outcome with the server's other tools
* **The server no longer knows the task**: the result may be lost, so ask Claude to find the outcome with the server's other tools before you run the job again
* **The task reached the seven-day tracking limit**: the job can still be running. In a cloud session, ask Claude to check it again. In a chat, ask Claude to find the outcome with the server's other tools

#### Status messages on an MCP task

These messages, in a task's `/tasks` entry or its closing transcript line, mean Claude Code can't reach the server or the task. While one shows in `/tasks`, the job may still be running, and Claude Code keeps checking. The `300s` and configuration messages stay on the entry even after contact returns.

| Message | What you can do |
| - | - |
| `reconnecting…` | If it remains, reconnect from `/mcp` |
| `server '<name>' did not reconnect within 300s` | Reconnect from `/mcp` |
| `needs a sign-in to <server>` or `server '<name>' asked for a sign-in, and none was accepted within 300s` | Sign in from `/mcp` |
| `status requests come back with errors; retrying…` or `the server rejected this task's id; asking again…` | Wait while Claude Code retries |
| `status requests to server '<name>' came back with errors, and none succeeded in 300s` | Check the server's health or logs |
| `server '<name>' is not configured in this session; the task may still be running on it` | If a claude.ai connector is still loading, wait for it. Otherwise, restore the server under the same name, then resume the session again |
| A message beginning `server '<name>' was reconfigured to a different transport since this task was created` | Restore the earlier connection settings, such as the URL, command, args, env, headers, or timeout, then resume the session again |
| A transcript line ending `outcome unknown.` | Claude Code stopped following the task, and a second call may repeat the work. Before calling the tool again, find out from the server what was done, for example by asking Claude to use the server's other tools |

#### Time limits on MCP tasks

Outside [cloud sessions and claude.ai chats](#mcp-task-results-in-the-cloud), a task in the background has no Claude Code time limit by default. The [tool call time limits](#time-limits-on-mcp-tool-calls), including the wall-clock limit and the idle timeout, apply until the server answers the call with the task. If you [make Claude wait](#make-claude-wait-for-the-result-of-an-mcp-task), they apply for the whole task. Answered status checks count as activity for the idle timeout.

#### Make Claude wait for the result of an MCP task

To make Claude wait for a task's result in an interactive terminal session, set one of two environment variables, for example in the `env` block of [`settings.json`](https://code.claude.com/docs/en/settings):

* **[`CLAUDE_CODE_MCP_AUTO_BACKGROUND_MS`](https://code.claude.com/docs/en/env-vars) set to `0`**: Claude waits for every MCP tool call until the call ends
* **[`CLAUDE_CODE_DISABLE_MCP_TASK_BACKGROUND`](https://code.claude.com/docs/en/env-vars) set to `1`**: Claude waits for a task's result. While [automatic backgrounding](#automatic-backgrounding-of-long-tool-calls) is on, the call moves to a background task after two minutes by default. Stay in the session until the call ends, because you lose its result when you exit or background the session

While Claude waits, pressing `Esc` or reaching the [wall-clock limit or idle timeout](#time-limits-on-mcp-tasks) ends the call, and Claude Code asks the server to cancel the task.

This example makes Claude wait for every MCP tool call:

```json settings.json theme={null}
{
  "env": {
    "CLAUDE_CODE_MCP_AUTO_BACKGROUND_MS": "0"
  }
}
```

