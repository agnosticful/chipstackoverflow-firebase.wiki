- [Create a post](#create-a-post)
- [Creating an answer to a post](#creating-an-answer-to-a-post)
- [Deleting an answer from a post](#deleting-an-answer-from-a-post)
- [Creating a comment to an answer](#creating-a-comment-to-an-answer)
- [Deleting a comment from an answer](deleting-a-comment-from-an-answer)
- [Deleting an answer from a post](#deleting-an-answer-from-a-post)
- [Like or dislike an answer](#like-or-dislike-an-answer)
- [Undo like or dislike an answer](#undo-like-or-dislike-an-answer)
- [Like or dislike a comment](#like-or-dislike-a-comment)
- [Undo like or dislike a comment](#undo-like-or-dislike-a-comment)

## Create a post

TBD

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
| `createdAt`| Timestamp | It must be `FieldValue.serverTimestamp()` |

## Deleting an answer from a post

Delete a Firestore document at `/posts/{postId}/answers/{answerId}`.

### Restriction

- Needs to be authenticated
- The target answer's `user` is the request user

## Creating a comment to an answer

Create a Firestore document to `/posts/{postId}/answers/{answerId}/comments/{commentId}`.

### Restriction

- Needs to be authenticated

### Data

| Key | Type | Conditions |
| --- | --- | --- |
| `answer` | Reference | It must point to the parent document (`/posts/{postId}/answers/{answerId}`). |
| `user` | Reference | It must point to the request user itself (`/users/{userId}`). |
| `body` | String | It needs to be more than or equal 8 character length and less than 65536 character length. |
| `likes` | Integer | It must be `0`. |
| `dislikes` | Integer | It must be `0`. |
| `createdAt`| Timestamp | It must be `FieldValue.serverTimestamp()` |

## Deleting a comment from an answer

Delete a Firestore document at `/posts/{postId}/answers/{answerId}/comments/{commentId}`.

### Restriction

- Needs to be authenticated
- The target comment's `user` is the request user

## Like or dislike an answer

Create a Firestore document to `/posts/{postId}/answers/{answerId}/reactions/{auth.uid}`.

### Restriction

- Needs to be authenticated

### Data

| Key | Type | Conditions |
| --- | --- | --- |
| `answer` | Reference | It must point to `/posts/{postId}/answers/{answerId}`. The document that the reference points to needs to exists. |
| `user` | Reference | It must point to `/users/{auth.uid}`. |
| `type` | `"LIKE"` or `"DISLIKE"` | `"LIKE"` to like or `"DISLIKE"` to dislike. |

## Undo like or dislike an answer

Delete the Firestore document at `/posts/{postId}/answers/{answerId}/reactions/{auth.uid}`.

### Restriction

- Needs to be authenticated

## Like or dislike a comment

Create a Firestore document to `/posts/{postId}/answers/{answerId}/comments/{commentId}/reactions/{auth.uid}`.

### Restriction

- Needs to be authenticated

### Data

| Key | Type | Conditions |
| --- | --- | --- |
| `comment` | Reference | It must point to `/posts/{postId}/answers/{answerId}/comments/{commentId}`. The document that the reference points to needs to exists. |
| `user` | Reference | It must point to `/users/{auth.uid}`. |
| `type` | `"LIKE"` or `"DISLIKE"` | `"LIKE"` to like or `"DISLIKE"` to dislike. |

## Undo like or dislike a comment

Delete the Firestore document at `/posts/{postId}/answers/{answerId}/comments/{commentId}/reactions/{auth.uid}`.

### Restriction

- Needs to be authenticated
