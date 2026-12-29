---
name: follow-up
description: Park the current tmux window in the `follow-up` session and add what it is waiting on to its name (e.g. "ENG-1234 indexing fix - waiting on CI"). Use for /follow-up [what it waits on] or "move this window to follow-up".
argument-hint: "[what the window is waiting on]"
---

# Move the window to follow-up

Move this session's tmux window into the `follow-up` session and add what it is waiting on to the window name.

## 1. Get what the window waits on

Use the skill argument as typed, with surrounding whitespace trimmed.

If the argument is empty, write it yourself from this conversation; do not ask. Name the person, check or event the work is blocked on, in 2–5 words (e.g. `CI`, `Nav's review`, `zb prod deploy`, `Steven's answer`).

## 2. Check for tmux

Run `echo "$TMUX_PANE"` as its own command. If it is empty, the session is not inside tmux: tell the user and stop. Otherwise keep the pane ID it prints (e.g. `%88`).

Pass the literal pane ID, not `$TMUX_PANE`, in every command below, and run each command on its own.

## 3. Rename the window

Read the current name:

```bash
tmux display-message -p -t %88 '#{window_name}'
```

If the name already ends with ` - waiting on <something>`, remove that part. The new name is `<name> - waiting on <what it waits on>`. Quote it in single quotes; escape any single quote in it as `'\''`.

```bash
tmux rename-window -t %88 '<new name>'
```

```bash
tmux set-option -w -t %88 allow-rename off
```

## 4. Move the window

Check if the `follow-up` session exists:

```bash
tmux has-session -t '=follow-up'
```

If it does not exist, create it. `new-session` always makes a first window, so name it and remove it after the move:

```bash
tmux new-session -d -s follow-up -n placeholder
```

If `tmux display-message -p -t %88 '#{session_name}'` prints `follow-up`, skip the move. Otherwise move it to the end of the session:

```bash
tmux move-window -s %88 -t '=follow-up:'
```

If you created the session in this step, remove the placeholder:

```bash
tmux kill-window -t '=follow-up:placeholder'
```

Do not switch the user's client. They stay where they are.

## 5. Report

Reply with one line: the new window name, and that it is now in `follow-up`.
