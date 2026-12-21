---
name: review-pr
description: Open a new tmux session named after a PR and start Claude in it with the PR link as the first prompt, so the user can continue the review there. Use for /review-pr <PR link or number>.
argument-hint: "<PR link or number>"
---

# Open a PR review session in tmux

Start a new tmux session for one PR, with Claude running in it and the PR link sent as its first prompt. The user asks the follow-up questions. Do not review the PR yourself.

## 1. Read the PR

If the argument is empty, ask for a PR link and stop. A bare number means a PR in `valkai-tech/onyx`.

```bash
gh pr view <PR> -R valkai-tech/onyx --json number,title,url
```

Use `-R` only for a bare number; a full link names its own repository. If `gh` fails, report the error and stop.

## 2. Write the name

Write a description of 2–6 words from the PR title, in plain lowercase: drop the `type(scope):` prefix and the `[ENG-…]` tag, and keep proper nouns and IDs. Example: `refactor(control-plane): [ENG-14589] call every environment with its identity token only` gives `control plane identity token calls`.

- Window name: `Review: <description>`
- Session name: `Review - <description>`. tmux does not allow `:` or `.` in a session name, so use ` - ` and replace any `.` with a space.

If a session with that name exists, switch to it (step 4) and tell the user it was already open. Do not start a second Claude.

## 3. Start the session

Run in the main onyx checkout. Pass the command as separate arguments, and use the absolute path to `claude`, because the tmux server's `PATH` can differ from this shell's.

```bash
tmux new-session -d -s '<session name>' -n '<window name>' -c ~/Documents/valkai/onyx \
  "$(command -v claude)" '<PR url>'
tmux set-option -w -t '=<session name>:' allow-rename off
```

The PR URL is Claude's first prompt, so Claude reads the PR when it starts and then waits for the user.

## 4. Switch to it

Claude Code strips `TMUX` from its shell, so switch the client the user is on:

```bash
tmux switch-client -c "$(tmux list-clients -F '#{client_tty}' | head -1)" -t '=<session name>:'
```

If more than one client is attached, list them and ask which one.

## 5. Report

Reply with one line: the session name and the PR link.
