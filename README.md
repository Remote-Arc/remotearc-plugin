# RemoteArc

Let your agent work on **your own computers**: the Mac on your desk, the Windows PC at the office, the Linux server in a rack. It uses the files, programs and sign-ins that are already there. Nothing is copied to a cloud machine first.

## What you can ask

- "Which of my computers is running low on disk space, and what takes the most room?"
- "Run the tests on my Linux server and show me what fails."
- "Copy the signed contract from my office PC to this Mac."
- "Every weekday at 9:00, check the backup on my server and tell me if it failed."

## Set up

1. Add this plugin and sign in to RemoteArc when asked. A free account is enough to start. With the Antigravity CLI: `agy plugin install https://github.com/Remote-Arc/remotearc-plugin`, then type `/plugin` in `agy`, open RemoteArc and choose **Sign in**.
2. On each computer you want to reach, install RemoteArc: https://remotearc.app/downloads
3. Choose what AI may do on that computer. A new computer starts as **read only**.

The `setup` skill walks you through it.

## Use it in Claude Code cloud sessions

Follow a Claude Code cloud session in RemoteArc Agents and answer it from your phone.

1. Add the RemoteArc connector in Claude.
2. Add this repository as a marketplace in Claude's plugins and add **remotearc**,
   or run `/plugin install remotearc --marketplace Remote-Arc/remotearc-plugin`.
3. Say anything in a cloud session. It shows up in RemoteArc Agents, where one press
   connects it.

This part is only for Claude Code, in the `claude-code` folder. Cursor and Antigravity
do not read it.

## What it adds

|                                  |                                                                                                                                                                                      |
| -------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **MCP server**                   | `https://mcp.remotearc.app/mcp`, hosted by RemoteArc, sign-in with OAuth. Files, commands and background processes, copying between computers, a browser, the screen, routines, undo |
| **Skill `setup`**                | Adds a computer, or finds out why one is missing                                                                                                                                     |
| **Skill `work-on-my-computers`** | How to work on another computer carefully                                                                                                                                            |
| **Skill `use-a-browser`**        | Works on a website: a browser of its own for the task, or the person's own Chrome tabs when they ask for that                                                                        |
| **Skill `use-the-screen`**       | Uses the mouse and keyboard for desktop apps that have no command or web page                                                                                                        |
| **Skill `run-on-a-schedule`**    | Runs a job later or again and again, with this app closed                                                                                                                            |

For Cursor and Antigravity: no hooks, no rules that are always on, no scripts and no
binaries.

The Claude Code plugin in `claude-code/` has hooks and one small script, and nothing
else. Once you add it, **every** Claude Code cloud session of yours sends RemoteArc
what you ask, what Claude says, the end of each turn and the permission questions
Claude asks you, so they show in RemoteArc Agents and you can answer from your phone.
A permission question names the tool and what it would do; apart from those
questions, nothing about the tools Claude uses or what they return is sent, and
nothing outside a cloud session. Of a session you have not connected in Agents,
RemoteArc drops what it sends and keeps only its id, the last part of its folder name
and when it was seen. To stop, remove the plugin or the connector:
`claude-code/README.md` says what else happens.

## You stay in control

- Each computer has its own access: read only, edit files, or full access.
- Saving a file outside the folders you trust waits for your approval, on the web or on your phone.
- Edits made with the file tools can be undone.
- One switch pauses all AI access. You can also remove one computer or one app.

With full access, a command runs with your own rights on that computer and is not sandboxed. Give it only to computers and apps you trust.

What your agent asks for passes through RemoteArc's service to the app you use. The audit record keeps the tool, the computer, the result and the time, not the contents of files or what a command printed. Privacy: https://remotearc.app/privacy

## Help

https://remotearc.app/docs · support@remotearc.app

This plugin is under the MIT licence. The RemoteArc service and apps have their own terms: https://remotearc.app/terms
