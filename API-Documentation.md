The Cryptoware Tech International API is organized around REST. Our API has predictable resource-oriented URLs, accepts JSON-encoded request bodies, returns JSON-encoded responses, and uses standard HTTP response codes and verbs.

API routes are not user-facing and should only be used by developers.

Resources:
 * Comments
 * Products
 * ProductLikes
 * CommentLikes

## Comments
Endpoints for the Comments resource: 
* Adding a comment: `POST /api/comments`
* Deleting a comment: `DELETE /api/comment/:id`
* Editing a comment: `PATCH /api/comment/:id`

## Products
Endpoints for the `Products`
 
### Search bar POST-> api/home/search
### Liking products POST -> -bouns- api/home/upvote