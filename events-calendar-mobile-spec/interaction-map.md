# Events / Calendar Interaction Map

This file translates the mobile design into implementation-facing states and data requirements for fluxerapp/fluxer-meta#3.

## Mobile Screen Inventory

| Screen | Primary user | Purpose | Required states |
| --- | --- | --- | --- |
| Community calendar | Member | Browse events in a calendar channel | upcoming, ongoing, ended, inaccessible location |
| Event detail sheet | Member | RSVP, inspect attendees, open location | not attending, attending, ongoing, ended, no channel access |
| Create/edit event | Creator | Publish or revise an event | draft, validation error, repeat on/off, password on/off, temporary guests on/off |
| My Journal calendar | Member | Manage all subscribed events | upcoming reminders, live join, completed history |
| External guest gate | Guest | Enter a shared event room | too early, live, password required, expired |
| Admin safety review | Moderator | Audit and moderate event abuse | creator, editors, attendees, temporary accounts, exports, destructive actions |

## Core Objects

### Calendar

- `calendar_id`
- `community_id`
- `home_instance_id`
- `channel_id`
- `name`
- `permission_view`
- `permission_create_event`
- `permission_manage_event`
- `created_at`
- `created_by_user_id`

### Event

- `event_id`
- `calendar_id`
- `community_id`
- `owner_user_id`
- `created_by_user_id`
- `created_at`
- `updated_at`
- `title`
- `description`
- `location_type`: `voice_channel`, `link_channel`, `text_channel`, `external_url`, or `none`
- `location_channel_id`
- `starts_at_utc`
- `ends_at_utc`
- `timezone_source`
- `repeat_rule`
- `password_required`
- `temporary_guest_enabled`
- `temporary_guest_scope`
- `status`: `draft`, `scheduled`, `ongoing`, `ended`, `deleted`

### RSVP

- `event_id`
- `user_id`
- `status`: `going` or `not_going`
- `source`: `community_calendar`, `my_journal`, `bot`, or `api`
- `updated_at`

### External Invite

- `invite_id`
- `event_id`
- `exporter_user_id`
- `kind`: `calendar_feed` or `single_event`
- `password_required`
- `revoked_at`
- `created_at`
- `last_used_at`
- `temporary_account_count`

### Temporary Account

- `temporary_account_id`
- `event_id`
- `display_name`
- `cookie_expires_at`
- `joined_at`
- `left_at`
- `converted_user_id`
- `friend_request_target_user_id`

## Permission Rules

1. Viewing a calendar event requires the same permission as viewing the calendar channel.
2. Viewing a linked channel location requires permission for the linked channel. If missing, show the event but disable the location row.
3. Creating events requires `create_event`.
4. Editing or deleting events requires ownership or `manage_event`.
5. Temporary accounts can only access the event-linked voice channel during the event window.
6. Bots should be able to create, edit, delete, RSVP, export, and subscribe through the same permission checks as users.

## Audit Events

- `calendar.create`
- `calendar.permission.update`
- `event.create`
- `event.update`
- `event.delete`
- `event.rsvp.update`
- `event.export.calendar_feed.create`
- `event.export.single_event.create`
- `event.export.revoke`
- `event.guest.temporary.create`
- `event.guest.temporary.join`
- `event.guest.temporary.leave`
- `event.guest.temporary.convert`
- `event.password.update`

Each audit row should include actor, target event, affected channel, community, source client, IP logging convention, and before/after fields where applicable.

## Notification States

- One hour before start: push and desktop notification.
- Five minutes before start: push and desktop notification.
- Event start: location becomes clickable when the user has access.
- Event end: event becomes greyed out and RSVP controls become read-only.

## External Guest State Machine

1. Before start time: invite page explains when the event starts.
2. During event window with no password: ask for sign-in or temporary display name.
3. During event window with password: ask for password first, then sign-in or temporary display name.
4. After event window: invite page explains the event is over and points to the exporter.
5. After temporary account leaves: show full account conversion and friend request prompt.

## Mobile UI Guardrails

- Keep destructive actions behind an admin-only full-screen review.
- Keep "I'm Going" sticky in event detail sheets.
- Do not hide inaccessible linked locations; show disabled access copy so users understand why they cannot join.
- Show all dates and times in the viewer's local time while storing canonical UTC.
- Avoid mixing calendar feed export and single-event invite export in one button.
