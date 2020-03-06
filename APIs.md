- [Creating an answer to a post](https://github.com/agnosticful/chipstackoverflow-firebase/wiki/APIs#creating-an-answer-to-a-post)
- [Putting a like or dislike to an answer or comment](https://github.com/agnosticful/chipstackoverflow-firebase/wiki/APIs/_edit#putting-a-like-or-dislike-to-an-answer-or-comment)
- [Undo a like or dislike to an answer or comment](https://github.com/agnosticful/chipstackoverflow-firebase/wiki/APIs/_edit#undo-a-like-or-dislike-to-an-answer-or-comment)

## Creating an answer to a post

Create a Firestore document to `/posts/{postId}/answers/{answerId}`.

### Restriction

- Needs to be authenticated

### Data

| Key | Type | Conditions |
| --- | --- | --- |
| `post` | Reference | It must point to the parent document (`/posts/{postId}`). |
| `user` | Reference | It must point to the request user itself (`/users/{userId}`). |
| `body` | String | It needs to be more than or equal 8 character length and less than 65536 character length. |
| `likes` | Integer | It must be `0`. |
| `dislikes` | Integer | It must be `0`. |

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
