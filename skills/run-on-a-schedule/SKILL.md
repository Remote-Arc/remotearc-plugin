---
name: run-on-a-schedule
description: Set up a RemoteArc routine that runs a job on one of the person's computers later or again and again, with this app closed. Use for "every weekday at 9", "in 20 minutes", "tell me when the disk is nearly full", and to see, pause or stop such jobs.
---

# Run something on a schedule

1. Do the job once now, with the same command on the same computer. Set up the routine only after it worked.
2. Agree on when it runs and in which time zone, on which computer and in which folder, and what the person wants to hear about: every result, or only a failure.
3. Call `create_automation` with commands that end by themselves and ask nothing. Give the routine a name the person would use.
4. The routine runs from RemoteArc, not from this chat. The computer has to be on and online at that time: say so.
5. A routine that sends, pays, publishes or deletes needs the person's clear yes to exactly that, now, because nobody may be watching later.
6. Say when it runs next, and where to see its results: https://agent.remotearc.app/automations
7. To look after routines use `list_automations`, `get_automation` and `manage_automation` (pause, resume, stop). Do not make a second one that does the same.
