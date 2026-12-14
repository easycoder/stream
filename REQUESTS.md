# Feature requests

Features wished for while working on this app. Add a row when a task works around a missing feature, and review the list at the end of the session.

| Date | Area | Request | Workaround used | Status |
| --- | --- | --- | --- | --- |
| 2026-12-14 | AllSpeak JS browser runtime | An `on input` event (and `on hover` in the pinned bundle), and a way for an `on click` handler on an anchor to leave the link's default navigation in place. The runtime's `on click` handler always returns `false`, which cancels an anchor's default action, so a link cannot both run a handler and follow its href. | The Document arrow is an `<a>` whose href is synced from the field on change; a one-line inline `onclick` guard refuses only the empty `#` case, and no AllSpeak `on click` handler is registered. | Open |
