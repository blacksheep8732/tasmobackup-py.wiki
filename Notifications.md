🇩🇪 [Deutsche Version](Benachrichtigungen)

# Notifications

## The event log

Everything important ends up under **Events** (top menu). If there are unread warnings or errors, the menu shows a red number and the start page a banner. Opening the page marks all entries as read. **Clear log** deletes all entries; old entries are also removed automatically after **Keep events (days)** (default 30).

| Event | Level |
|---|---|
| backup failed (device unreachable or won't hand out its configuration) | Error |
| update aborted because the backup before it failed | Error |
| device rejected the update command | Error |
| update stuck on the minimal firmware / device still reports the old version after the update | Error |
| minimal firmware – second stage re-triggered | Warning |
| device no longer reachable (only after **two** failed checks) | Warning |
| device reachable again, update finished, restore successful | Info |

A problem is reported **once**, not on every run: if a device is offline you get one message – and the next one only after it was fine in between.

## Set up notifications

Under **Settings → Notifications**:

| Field | Meaning |
|---|---|
| **Target URL** | where to report to. Empty = event log only |
| **Format** | `ntfy / Gotify` (ntfy format) or `JSON-Webhook` |
| **Notify from level** | `Info`, `Warning` or `Error` (default: Warning) |

**Save & send test message** saves and immediately sends a probe message; the result appears at the top of the page.

### ntfy

- **Target URL:** your topic, e.g. `https://ntfy.sh/my-secret-topic` or the address of your own ntfy server
- **Format:** `ntfy / Gotify`

The message arrives with the title "TasmoBackup: <device>", a matching priority (Info 3, Warning 4, Error 5) and an icon. Non-ASCII characters in device names work.

> [!TIP]
> On ntfy.sh anyone who knows a topic's name can read it – pick a name that is hard to guess.

### Gotify

Gotify does **not** understand the ntfy format (it requires a `message` field) – despite the label in the drop-down. Use:

- **Target URL:** `https://<your-gotify>/message?token=<app token>`
- **Format:** `JSON-Webhook`

The message then shows your Gotify app's name as its title; in this format the device name is not part of the message text.

### JSON webhook

For your own automations (e.g. Node-RED, Home Assistant) the app sends a `POST`:

```json
{"level": "error", "device": "Attic", "message": "backup failed — device unreachable", "time": "2026-09-19T03:12:45Z"}
```
