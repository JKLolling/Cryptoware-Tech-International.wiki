The Cryptoware Tech International API is organized around REST. Our API has predictable resource-oriented URLs, accepts JSON-encoded request bodies, returns JSON-encoded responses, and uses standard HTTP response codes and verbs.

API routes are not user-facing and should only be used by developers.

Resources:
 * [Comments](#comments)
 * [Products](#products)
 * [ProductLikes](#productlikes)
 * [CommentLikes](#commentlikes)

## Comments
Endpoints for the `Comments` resource: 
* Adding a comment: `POST /api/products/:id/comments`
* Retrieving all the comments for  product: `GET /api/products/:id/comments`
* Deleting a comment: `DELETE /api/comments/:id`
* Editing a comment: `PATCH /api/comments/:id`

## Products
Endpoints for the `Products` resource
* Searching for a product: `GET /api/products/:keyword`

## CommentLikes
Endpoints for the `CommentLikes` resource:
* Liking a comment: `POST /api/comments/:id/likes`
* Getting the total number of likes from a comment: `GET /api/comments/:id/likes`

## ProductLikes
Endpoints for the `ProductLikes` resource: 
* Liking a product: `POST /api/products/:id/likes`
* Getting the total number of likes from a product: `GET /api/products/:id/likes`