To create a plain-text note, POST an activity to the user's feed (`/api/user/fred/feed`) like so:

```json```
{
    "verb": "post"
    "object": {
        "objectType": "note",
        "content": "Hello, World!"
    }
}
