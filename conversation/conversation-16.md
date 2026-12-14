# Conversation 16 — Stream Key field

Date: 2026-11-25

---

## Summary

Some stream URLs are a base URL plus a separate stream key. This change adds a
Stream Key to the booking record and to the admin form, directly under Stream
URL, so new bookings can carry both parts.

No migration: older records simply have no `stream_key`, read back as empty, and
need no edit. Every newly saved record gets the item, defaulting to `''` in
`bookings-save.php`, matching how the other optional stream fields behave.

## User (2026-11-25)

I must cater for stream URLs that take the form of a base URL and a separate
stream key. Can you add a new item to the data record to hold the stream key,
and a new UI field that shows after Stream URL, called Stream Key. There should
be no need to edit previous records as this field will be empty for all of
them, but it must be there for new ones.

## Assistant (2026-11-25)

Added `stream_key` to the record built by `bookings-save.php` (empty default,
so new records always carry it) and to the request body assembled by `OnSave`
via `JsonAddString`. In `admin-main.allspeak` the new `StreamKeyInput` and
`StreamKeyRow` follow the Stream URL pair through declaration, attachment,
form reset, record population, and the service/expense/slideshow visibility
rules. `admin.json` defines the row as **Stream Key** (text input) between the
Stream URL and Dacast rows in the Data panel. Existing records need no change:
a missing `stream_key` reads as empty. Doc-block hashes refreshed; analyser
clean. The viewer (`stream-main.allspeak`) is untouched.
