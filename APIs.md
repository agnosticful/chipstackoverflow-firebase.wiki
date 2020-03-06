## Putting a like or dislike to an answer or comment

Create a Firestore document to `/users/{userId}/reactions/{reactionId}`.

### Restriction

- Needs to be authenticated
- Be allowed doing of the request user itself

### Data

| Key | Type | Conditions |
| --- | --- | --- |
| `to` | Reference | It must point to `/posts/{postId}/answers/{answerId}` or `/posts/{postId}/comments/{commentId}`. The document that the reference points to needs to exists. |
| `type` | `"LIKE"` or `"DISLIKE"` | `"LIKE"` to like or `"DISLIKE"` to dislike. |

## Undo a like or dislike to an answer or comment

Delete a Firestore document at `/users/{userId}/reactions/{reactionId}`.

### Restriction

- Needs to be authenticated
- Be allowed doing of the request user itself
