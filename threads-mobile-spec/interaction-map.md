# Threads Mobile Interaction Map

This file maps the mobile design package for fluxerapp/fluxer-meta#5 to implementation states.

## Mobile Screen Inventory

| Screen | Purpose | Core states |
| --- | --- | --- |
| Message action rail | Start or join a thread from a message | can start, cannot start, existing thread |
| Create thread sheet | Name and configure a new thread | default 7 days, no parent message, permission failure |
| Inline thread card | Show a thread below its parent message | open, closed, archived, unread, joined |
| Thread view | Treat a thread as a channel | preview, joined, closed, archived |
| Channel drawer | Show parent channels and joined or preview threads | joined persistent, preview temporary, archived read-only |
| Thread list sheet | Browse all threads in a channel | open, closed, archived, actions by role |
| Thread action sheet | Leave or moderate a thread | leave, open, close, archive, unarchive, delete |
| Admin safety review | Browse and moderate by ThreadID | found thread, found channel, missing id, deleted thread |

## Core Objects

### Thread

- `thread_id`
- `parent_channel_id`
- `community_id`
- `creator_user_id`
- `creator_username_at_creation`
- `parent_message_id`
- `thread_name`
- `created_at`
- `expires_at`
- `state`: `open`, `closed`, `archived`, or `deleted`
- `last_message_id`
- `last_message_author_id`
- `last_message_at`

### Thread Membership

- `thread_id`
- `user_id`
- `joined_at`
- `join_source`: `creator`, `message_sent`, `thread_card`, `thread_list`, `bot`, or `api`
- `left_at`
- `notification_mode`

### Message

- `message_id`
- `channel_id`
- `thread_id`
- `parent_message_id`
- `author_user_id`
- `created_at`
- `body`

### Channel Drawer Row

- `row_type`: `channel`, `joined_thread`, or `preview_thread`
- `channel_id`
- `thread_id`
- `parent_channel_id`
- `label`
- `state`
- `visible_until_navigation`

## Permission Rules

1. Thread creation inherits parent channel visibility and the role-level thread permission.
2. If creation permission is absent, mobile hides the action rail thread icon, context-menu item, and slash autocomplete.
3. Permission is checked again on submit; a changed permission shows inline failure instead of silently closing the sheet.
4. Threads inherit parent channel permissions and notification settings.
5. Manage-channel users can open, close, archive, unarchive, and delete threads.
6. Manage-channel users are not automatically joined to threads.
7. Bots can perform the same thread actions as users under the same permission checks.

## Mobile State Rules

### Start Surfaces

- Message action rail: thread icon between reply and forward.
- Long-press/context sheet: Start new thread.
- Slash command: `/thread`.
- Existing thread: all start surfaces become Join thread.

### Preview State

- Tapping a thread card opens the thread as preview.
- Preview thread appears in the drawer under the parent channel with a Preview badge.
- Preview row disappears when the user navigates away unless the user joins or sends a message.

### Joined State

- Creator is joined automatically.
- Sending a message in a preview thread joins it.
- Tapping Join joins it.
- Joined thread persists under the parent channel until the user leaves, the thread is archived, or the thread is deleted.

### Closed And Archived

- Closed threads are readable and can be reopened by sending a message.
- Archived threads are readable if permitted but cannot be reopened by normal users.
- Archived threads do not show Leave for normal users.
- Manage-channel users see Unarchive and Delete actions.

## API Events

- `THREAD_CREATE`
- `THREAD_JOIN`
- `THREAD_LEAVE`
- `THREAD_PREVIEW`
- `THREAD_CLOSE`
- `THREAD_OPEN`
- `THREAD_ARCHIVE`
- `THREAD_UNARCHIVE`
- `THREAD_DELETE`
- `THREAD_MESSAGE_CREATE`
- `THREAD_PERMISSION_DENIED`

## Audit Events

- `thread.create`
- `thread.join`
- `thread.leave`
- `thread.close`
- `thread.open`
- `thread.archive`
- `thread.unarchive`
- `thread.delete`
- `thread.permission.update`
- `thread.admin.browse`

Audit rows should include actor, target thread, parent channel, community, source client, source IP logging convention, and before/after state when applicable.

## Admin Safety Requirements

- Message Tools accepts either `ChannelID` or `ThreadID`.
- Browse label changes to Browse Thread when a thread is resolved.
- Thread safety header includes:
  - parent channel link
  - thread link
  - creator user link
  - community link
  - current thread state
- Community channel lists show thread rows under parent channels with a shorter height and slight indentation.
- Deleted threads remain searchable by ID for moderation retention windows.

## Mobile UI Guardrails

- Do not hide closed or archived thread state; show it near the title and composer.
- Keep the parent message visible in thread view so mobile users know the context they entered.
- Avoid putting every thread in the channel drawer by default. Only joined and previewed threads appear there.
- Avoid making threads feel like forums; keep the fast "zoom in from a message" model.
- Keep destructive moderation actions in a confirmation sheet.
