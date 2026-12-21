---
name: close
description: Ask another Claude session in a zellij pane whether it is safe to close, and close it and its pane once it says yes. Use when the user types /zellij:close with a session name or @mention, or asks to close a finished session after checking with it.
argument-hint: "<session name or @mention>"
allowed-tools:
  - Bash(zellij action list-panes:*)
  - Bash(zellij action dump-screen:*)
---

# close

Close the Claude session named in `$ARGUMENTS`, but only after it agrees.
The session may be given as a bare name, `@name`, or `name [ref]`.

The `zellij` skill in this plugin has the commands for finding, reading
and closing a pane. Follow its "Close a Claude session and its pane"
section for the mechanics. This skill adds the order and the check.

## Steps

1. Find the pane. Match the session name against `list-panes --json`
   (the pane title or the `-n <name>` in `pane_command`). If none or
   more than one match, stop and tell the user.
2. Read the pane with `dump-screen --ansi`, not a plain `dump-screen`.
   Text after `❯` may be a grey suggestion rather than a draft, and a
   plain dump drops the colour that tells them apart. Text with a style
   sequence between `❯ ` and the text (a grey `ESC[38;…m` or faint
   `ESC[2m`) is a suggestion: `/exit` replaces it, so go ahead. Text
   that follows `❯ ` directly is the user's draft: do not type over it;
   report it and stop. See "Tell a suggestion from a draft" in the
   `zellij` skill.
3. Ask the session. Send it a message (SendMessage, to the name exactly
   as `ListAgents` prints it):

   > Is it safe to close this session? Reply "safe to close" in one line
   > if no background job or cleanup is left; otherwise name what is
   > left in one line.

   Wait for the reply. Do not poll; the reply arrives as a message.
4. If it names something left, do not close. Tell the user what is left
   and stop.
5. If it says yes, read the pane again with `dump-screen --ansi` before
   typing anything. The dump from step 2 is stale: it was taken before
   the session answered. Check two things on the fresh dump:
   - The session's last message in the pane. The one-line reply sent
     to you is not the whole answer; the session often writes more in
     its own pane (what it moved where, what to pick up later). Pass
     anything the user needs into the report in step 7.
   - The prompt box, as in step 2. The user may have started typing
     since then, and the session may still be finishing its turn (the
     status line shows "esc to interrupt"). Wait for an idle prompt.
6. Exit and close as the `zellij` skill describes: `/exit`, Enter, wait
   for "Resume this session with:", then `close-pane`.
7. Report to the user in one or two lines: that it is closed, the reason
   it was safe, anything from the session's last message the user needs,
   and the resume command from the screen.

If the session does not answer (it exited, or it holds the message for
its user's approval), tell the user and leave the pane open.
