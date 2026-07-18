# Design: Compose-in-buffer for claudemacs

**Date:** 2026-07-18
**Status:** Implemented

## Problem

claudemacs has no dedicated "pop my prompt into a normal buffer" command. Prompts
are read from the minibuffer via `claudemacs--read-multiline-string`, which supports
multi-line input (`S-<return>` inserts a newline, `<return>` submits, `C-g` aborts
but saves the draft to history). That is usable but is not a full Emacs editing
environment: no normal buffer, no easy navigation/editing of a long prompt, no way to
leave it open while you look something up.

## Goal

A dedicated compose buffer where the user writes a prompt with full Emacs editing,
then sends it to the active session (or all sessions with `C-u`) with `C-c C-c`, or
cancels with `C-c C-k`. Reachable from the transient menu **and** as an escape hatch
from the existing minibuffer prompt.

## Approach

Reuse the existing action/sender split. The current flow is synchronous:

```
command → claudemacs--send-action-to-sessions(action-fn, send-to-all)
            → (funcall action-fn) computes context, reads minibuffer,
              returns a plist (:message :no-return :no-switch :user-message)
            → sends plist to session(s)
```

The compose buffer plugs into this same plumbing: at send time it builds the same
`:message` plist and hands it to `claudemacs--send-action-to-sessions`, so
single-session/all-sessions dispatch, process validation, buffer switching, and the
user-facing "sent to N sessions" message all come for free.

## Components

### 1. Major mode `claudemacs-compose-mode` (derived from `text-mode`)

- Keymap:
  - `C-c C-c` → `claudemacs-compose-send`
  - `C-c C-k` → `claudemacs-compose-cancel`
- Header line shows hints + state, e.g.
  `Compose → all sessions | context: foo.el:42-50 | C-c C-c send · C-c C-k cancel`.
- Buffer-local vars captured at open time:
  - `claudemacs-compose--context-text` — the pre-computed context string (may be empty)
  - `claudemacs-compose--send-to-all` — the prefix-arg flag
  - `claudemacs-compose--window-config` — to restore on send/cancel

### 2. `claudemacs--open-compose-buffer (context-text send-to-all &optional prefill)` (internal)

- Creates a **fresh** `*claudemacs: compose*` buffer via `generate-new-buffer` so an
  in-progress draft is never clobbered.
- Enables the mode first (mode init runs `kill-all-local-variables`), then stores the
  buffer-local vars, inserts `prefill`, sets the header line, and pops to the buffer.

### 3. `claudemacs-edit-message-in-buffer (&optional send-to-all)` — standalone command

- `(interactive "P")`.
- Computes context the same way `claudemacs--execute-request-action` does **when the
  current buffer visits a project file**: region → line range, else current line.
- When it is **not** a file buffer (`buffer-file-name` is nil), it opens with **no
  context** instead of erroring — so it doubles as a general "ask in a buffer".

### 4. Minibuffer escape hatch — `C-c C-e`

- Bound inside `claudemacs--read-multiline-string`.
- Grabs the current minibuffer text and hands off to the compose buffer, **preserving
  whatever context that prompt had already computed** and the `send-to-all` flag,
  passing the partial text as prefill.

## Cross-cutting wiring (the escape hatch)

The readers are synchronous, so a compose handoff must *abort the send* and defer to
the buffer. Minimal touch to shared code — one `throw`, one `catch` per reader, one
guard:

- `claudemacs--read-multiline-string` binds `C-c C-e` to a command that
  `throw`s `'claudemacs--compose-handoff` with `(cons 'handoff (minibuffer-contents))`.
- `claudemacs--execute-request-action` and `claudemacs--ask-without-context-action`
  wrap their `claudemacs--read-multiline-string` call in
  `(catch 'claudemacs--compose-handoff …)`. A normal return is a string; a handoff is
  a `(handoff . TEXT)` cons. On a handoff they call `claudemacs--open-compose-buffer`
  with the **already-computed** `context-text`, the `send-to-all` flag, and the
  partial text as prefill — then return `'(:defer t)`.
- `send-to-all` is threaded into the action functions via the dynamic variable
  `claudemacs--compose-send-to-all`, bound by `claudemacs--send-action-to-sessions`
  around the `funcall`, so the action signatures stay unchanged.
- `claudemacs--send-action-to-sessions` guards the send: when the action result has
  non-nil `:defer`, it sends nothing (the compose buffer has taken over).

## Send / cancel flow

- **`claudemacs-compose-send`**: trim-check for empty body (`user-error`, buffer stays
  open); assemble `context-text` + body into the message; **kill compose buffer →
  restore window-configuration → send**. Sending reuses
  `claudemacs--send-action-to-sessions` by passing a lambda that returns the
  `:message` plist.
- **`claudemacs-compose-cancel`**: kill buffer, restore window-configuration, no send.
- Validation (`claudemacs--validate-process`) runs at **send** time (the session could
  die while composing), not at open time.

## Menu + tests

- Transient `Actions` group: `("c" "Compose in Buffer" claudemacs-edit-message-in-buffer)`.
- Tests in `claudemacs-actions-test.el` (`:compose` tag): existence/commandp, mode
  keybindings, fresh-buffer creation + no-clobber, context computation (file vs
  non-file), message assembly, empty-body rejection, cancel-without-send, handoff
  throw/catch producing `:defer`, and the `:defer` send guard. Plus a transient-menu
  `c`-key integration test.

## Notes / not covered by automated tests

- The literal `C-c C-e` minibuffer keybinding and the header-line rendering are not
  exercised in batch (they need an interactive minibuffer/display). The handoff
  *logic* (throw → catch → `:defer` → open compose buffer) is tested at the
  action-function level; the keybinding wiring is verified by reading and
  byte-compilation. Worth a manual smoke test via `make test-e2e-interactive`.
