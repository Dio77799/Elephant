# Exporting your data

**Settings → Chat backup → Export my data** makes three files and opens the system share sheet, so they can go to a file manager, a cloud app or an email:

| File | What it is |
|---|---|
| `elephant-chats-<date>.html` | The chats on this phone as a page any browser opens. Nothing is loaded from elsewhere. |
| `elephant-chats-<date>.json` | The same chats for programs. |
| `elephant-account-<date>.json` | What the server keeps about the account, as [`GET /api/users/me/export`](API_CONTRACTS.md#13-export-your-data) returns it. If the server can't be reached, the chats are still exported and the app says so. |

None of them is encrypted: anyone who gets them can read them. They can't be restored either; that is what the [encrypted backup](../mobile/lib/services/backup.dart) is for.

The chats come from the phone, not the server. Direct messages are end to end encrypted, so the server only has ciphertext that it can't turn back into text.

## The chats JSON file

```json
{
  "app": "elephant",
  "format": 1,
  "user_id": "<UUID>",
  "exported_at": "2026-11-25T18:00:00.000Z",
  "chats": [
    {
      "id": "<UUID of the other person, or of the group>",
      "title": "Maya",
      "username": "maya.0042",
      "is_group": false,
      "messages": [
        {
          "id": "<UUID>",
          "sender_id": "<UUID>",
          "sender_name": "You",
          "text": "See you at 6",
          "kind": null,
          "data": null,
          "created_at": "2026-11-20T09:01:00.000Z",
          "edited_at": null,
          "deleted_at": null,
          "delivered_at": "2026-11-20T09:01:02.000Z",
          "expires_at": null,
          "is_read": true,
          "reply_to_id": null,
          "sent": true
        }
      ],
      "calls": [
        {
          "id": "<UUID>",
          "outgoing": true,
          "outcome": "answered",
          "started_at": "2026-11-20T09:07:00.000Z",
          "duration_seconds": 75
        }
      ]
    }
  ]
}
```

- `chats` are ordered by their latest message or call, newest first, as in the chat list. Messages are oldest first.
- `title` and `sender_name` are what this phone shows: a nickname you gave the person, else their name. Your own messages are `"You"`.
- `text` is the message as typed, with mentions as plain `@Name`. A message this phone could not decrypt starts with `🔒`. A message deleted for everyone has an empty `text` and a `deleted_at`.
- `kind` and `data` are the [structured payload](API_CONTRACTS.md#structured-messages) when the message has one, for example a shared location, a poll or a `timer`. Actions (`reaction`, `vote`, `pin`) change another message rather than being one: they are in the JSON but not on the page, and not counted as messages.
- `sent` is false for a message still waiting to go out.
- Times are UTC, in ISO 8601.

`format` goes up if a field changes meaning. New fields can appear without it.

## The page

One section per chat, with a list of chats at the top. Each message shows who sent it, the text and when (in the phone's time zone), and `edited` if it was edited. Calls appear in the chat where they happened. Locations and shared contacts show a short label, as in the chat list; the JSON file has the details.
