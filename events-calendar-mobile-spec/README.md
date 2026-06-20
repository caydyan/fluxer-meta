# Events / Calendar Mobile Design Spec

This package addresses the mobile design input requested in
[fluxerapp/fluxer-meta#3](https://github.com/fluxerapp/fluxer-meta/issues/3).

## Review Entry Points

- [prototype.html](prototype.html) - static mobile review prototype with six core screens and lightweight state toggles.
- [interaction-map.md](interaction-map.md) - implementation-facing flow, permission, audit, and data notes.

The intent is to give product, mobile, server, and moderation reviewers a shared decision surface before a full implementation starts.

## Scope Covered

| Issue need | Design coverage |
| --- | --- |
| Community calendar discovery | Calendar channel placement, date rail, list density, ongoing and ended states |
| Event subscription | Event detail sheet, sticky RSVP action, attendee preview, reminder states |
| Event creation and editing | Full-screen mobile flow with basics, schedule, location, repeat, access, and review |
| My Journal calendar | Personal calendar list that mirrors community event details and RSVP state |
| External calendar and event export | Separate subscribe-calendar and invite-to-event surfaces |
| Temporary guest access | Early, live, password-required, and expired invite states |
| Instance and community safety | Mobile admin review with creator, edit trail, temporary accounts, attendees, and destructive actions |
| Bot and audit parity | Audit event inventory and API parity notes in `interaction-map.md` |

## Product Decisions

1. Calendar channels should be visible as first-class channels on mobile, pinned above rooms when present.
2. Event detail should open as a bottom sheet, not a full route, so users keep community context while checking RSVP, attendees, and location access.
3. Event creation should use a full-screen stepped flow because start/end time, repeat, password, temporary guest, and location validation are too dense for one modal.
4. Export should split into two explicit choices: subscribe to a calendar feed or share one event invite. This keeps CalDAV-style subscriptions separate from temporary voice-channel guest access.
5. Temporary account entry should be time-gated and event-scoped. The UI exposes four states: too early, live, password required, and ended.
6. Admin review should surface the same event object as the member UI plus safety-only metadata: creator, editors, temporary accounts, export history, attendees, linked channel, password state, and audit trail.

## Acceptance Mapping

### Megan - Subscribe And Attend

- Finds the calendar channel in a community.
- Opens an event detail sheet.
- Sees local time, location, creator, attendee preview, and access warning if the linked channel is hidden.
- Toggles "I'm Going" from the event sheet and from My Journal.
- Receives visible one-hour and five-minute reminder states.
- Sees ongoing events become joinable and completed events greyed out.

### Hazel - Create Events

- Starts from a date tap in the calendar channel.
- Completes a full-screen create flow.
- Selects local start/end time, repeat cadence, linked voice or link channel, optional password, and temporary guest access.
- Reviews the event before publish.
- Is marked attending automatically while remaining free to remove her RSVP later.

### Alex - Manage Events

- Grants event permissions at the community role level.
- Reviews who created and edited an event.
- Edits or deletes an event from admin review.
- Sees audit log events that a bot can ingest.

### Joey - External Guests

- Exports either a calendar feed or one event invite.
- Shares a link that is blocked before the event window, live during the event window, password-gated when needed, and expired after the event.
- Lets guests join with a temporary event-scoped account.
- Shows post-call account conversion and friend request prompts after a temporary guest leaves.

## Open Questions

- Should editing a recurring event apply to the full series by default, or only future instances?
- Should event password changes invalidate existing one-off invite links?
- How long should completed event attendee and temporary-account records remain visible to mobile admins?
- If a user loses access to a community channel, should the event stay visible in My Journal as inaccessible, or disappear completely?

## Validation

- `prototype.html` uses no external assets or runtime dependencies.
- The layout is responsive for mobile review widths and desktop side-by-side review.
- Controls in the prototype change local visual state only; no network or account access is required.
