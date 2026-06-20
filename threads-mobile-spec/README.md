# Threads Mobile Design Spec

This package addresses the mobile design input requested in
[fluxerapp/fluxer-meta#5](https://github.com/fluxerapp/fluxer-meta/issues/5).

## Review Entry Points

- [prototype.html](prototype.html) - static mobile review prototype with core thread states.
- [interaction-map.md](interaction-map.md) - implementation-facing model for permissions, states, API events, and audit/safety needs.

The package is intentionally mobile-first. Earlier broad desktop-plus-mobile packages were closed; this version focuses on the maintainer comment that Fluxer is specifically needing mobile designs.

## Scope Covered

| Issue need | Mobile coverage |
| --- | --- |
| Start thread from a message | Message action rail, long-press/context action, and `/thread` command entry |
| Existing thread on a message | "Join thread" state replaces "Start new thread" and prevents duplicate thread creation |
| Thread creation modal | Mobile bottom sheet with thread name, lifetime, first-message preview, and permission failure state |
| Inline thread card | Indented card below parent message with connector line, title, last message, timestamp, and author avatar |
| Preview vs joined sidebar | Mobile channel drawer shows preview threads temporarily and joined threads persistently |
| Thread list in channel topbar | Mobile thread-list sheet with open, closed, and archived threads ordered by last message |
| Leave, close, reopen, archive | Context sheet exposes actions based on user role and thread state |
| Instance-level safety | Admin mobile review shows ThreadID lookup, parent channel, creator, community, messages, and moderation actions |

## Product Decisions

1. Mobile thread entry should be reachable from the message action rail and long-press context menu, not only from a slash command.
2. A message can own only one thread. If a thread exists, all start surfaces become "Join thread".
3. Thread creation should be a bottom sheet because it is tied to the parent message and needs only a short form.
4. The thread itself should navigate like a channel, but the parent message remains visible in a compact pinned context block at the top of the thread.
5. Previewed threads appear in the channel drawer with a "Preview" label and disappear when the user leaves, unless they send a message or tap Join.
6. Joined threads persist under the parent channel in the drawer and keep the issue's indentation and connector-line mental model.
7. Closed threads can be reopened by normal users sending a message; archived threads require manage-channel permission.
8. Instance safety views must treat threads as browseable moderation targets, not hidden children of channels.

## Acceptance Mapping

### Starting A Thread

- A user can tap a thread icon on a message, long-press the message, or type `/thread`.
- Users without permission do not see start actions or autocomplete.
- If permission changes while the sheet is open, confirmation fails and shows inline error copy.
- The created inline card appears under the parent message and uses the primary accent outline.

### Joining And Previewing

- Tapping a thread card opens a preview.
- Preview causes the thread to appear in the channel drawer temporarily.
- Sending a message or tapping Join persists the thread under the parent channel.
- Joined threads are ordered by creation time in the drawer.

### Managing Threads

- Any user can leave joined open or closed threads.
- Manage-channel users can open, close, archive, unarchive, and delete.
- Archived threads are viewable but not reopened by normal users.
- The channel topbar thread icon opens a list of all threads in that channel, including closed and archived.

### Admin Safety

- Admin Message Tools accept ChannelID or ThreadID.
- If the ID is a thread, the UI changes to Browse Thread.
- The safety view links parent channel, thread, creator, community, and creator profile.
- Community admin channel lists show threads indented under parent channels.

## Open Questions

- Should mobile joined-thread drawer order be creation time, as the issue specifies, or last activity for easier return?
- Should preview state survive an app background/resume cycle?
- How long should deleted thread metadata remain searchable in instance safety tools?
- Should a closed thread show a composer with reopening copy, or a separate Reopen button?

## Validation

- `prototype.html` has no external dependencies.
- It can be opened directly from the filesystem.
- Controls mutate local visual state only and do not require accounts, servers, tokens, or network access.
