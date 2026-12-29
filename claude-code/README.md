# RemoteArc Agents for Claude Code cloud sessions

```
/plugin install remotearc --marketplace Remote-Arc/remotearc-plugin
```

This plugin lets a person follow a Claude Code cloud session in RemoteArc
Agents. It brings hooks only: they call `report_cloud_session` on the person's
own RemoteArc connector, so nothing here signs in and no RemoteArc server is
added.

- `hooks/connect.mjs` runs when a cloud session starts, on each message, on each
  paragraph and at the end of each turn, until it has done its job. It learns the
  name this session gives the person's RemoteArc connector from the session's own
  transcript, where Claude Code lists the tools it can use: the one that has
  `report_cloud_session`. It reads tool names only. It writes the hooks in
  `hooks/report-hooks.json` into the session's `~/.claude/settings.json`, with
  that name and the session's own id, keeps a note in
  `~/.claude/remotearc-agents.json`, and from then on does nothing. Other hooks
  are left as they are. Outside a cloud session it changes nothing, and on any
  error it changes nothing and lets the session go on.
- Claude Code lists the tools in the transcript by the end of the first turn,
  so **reports start from the end of the first turn after the plugin is
  added**; what was said before that is not sent. A new session may connect to
  RemoteArc only after its first turn, so its first message or two may not be
  on the page. Where Claude Code lists no
  tools (a person with few of them), Claude is asked once, at the second
  message, to call `report_cloud_session` with the event "hello", which RemoteArc
  drops; reports start after that turn.
- When a session starts again, the name is looked up again, and the hooks are
  written again if the connector was removed and added under another name.
- `UserPromptSubmit`, `MessageDisplay` and `Stop` hand over what was asked,
  each paragraph Claude says and the end of a turn. Apart from the
  permission questions below, nothing about the tools Claude uses or what they
  return is handed over.
- `PermissionRequest` waits for the person's answer in RemoteArc for four
  minutes, and their phone is told. With no answer by then, Claude goes on with
  other work; the question stays in RemoteArc, and when the person answers,
  Claude is told and the same request is allowed once. "Always allow" is offered
  only where Claude Code suggests a rule, lasts until the session ends and is
  never written to the person's settings.

Once the plugin is added, each part of every cloud session of this person is
sent to RemoteArc. Of a session that is not attached in Agents, RemoteArc keeps
only its id, the last part of the folder it works in and when it was seen, so
that Agents can offer to attach it: the 5 newest, listed for 7 days. It drops
everything the session said.

Without the hooks, the person can ask Claude to report to RemoteArc itself; the
tool's description says how.

## To stop

Remove or turn off the plugin in Claude's plugins, or remove the RemoteArc
connector. A session already open keeps the hooks the plugin wrote into it until
that session ends; with the connector removed they send nothing. In RemoteArc
Agents, detaching a session stops showing it there.
