---
name: setup
description: Set up RemoteArc or find out why a computer is missing or offline. Use when someone has just installed RemoteArc, asks how to begin, or their computer is not in the list.
---

# Set up RemoteArc

Two things are needed, and neither replaces the other: this app signed in to RemoteArc, and the RemoteArc app running on each computer it should reach.

1. Call `list_devices`.
2. **A computer is online:** say which ones are ready and ask what to do. Do not suggest installing again.
3. **A computer is listed but offline:** it is off, asleep, or RemoteArc is not running there. Ask the person to open RemoteArc on that computer. Do not add it a second time.
4. **No computer is listed:** give this link, to open on the computer they want to reach: https://remotearc.app/downloads (Mac, Windows and Linux; nothing else to install first). In a terminal on Mac or Linux this does the same: `curl -fsSL https://remotearc.app/install.sh | sh`
5. The app opens a page to add the computer. The person signs in with the same RemoteArc account as here, compares the short code and chooses what AI may do on that computer. A new computer starts as read only.
6. Call `list_devices` again. Say that it works only when the computer shows as online, then offer one small thing that only reads, such as how much disk space is free.

Never ask for a password, a pairing code or a one-time code in the chat. The computers, their permissions and a switch that pauses all AI access are at https://agent.remotearc.app/devices
