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

### Adding a Comment
Adds a comment to a product 
   
`POST /api/products/:id/comments`    
  
Path Parameters 
| Parameter | Type | Description                                        | Notes    |
|-----------|------|----------------------------------------------------|----------|
| `id`      | `id` | `id` of the product that the comment will go under | required |
  
Body Parameters
| Parameter   | Type               | Description                                 | Notes    |
|-------------|--------------------|---------------------------------------------|----------|
| `body`      | non-empty `string` | message `body` of the comment being created | required |

### Retrieving all the comments for a product
Retrieves all the comments for a specific product  
  
`GET /api/products/:id/comments`
  
Path Parameters

| Parameter | Type | Description          | Notes    |
|-----------|------|----------------------|----------|
| `id`      | `id` | `id` of the product  | required |

### Deleting a comment
Deletes a specific comment
  
`DELETE /api/comments/:id`
 
Path Parameters
| Parameter | Type | Description                   | Notes    |
|-----------|------|-------------------------------|----------|
| `id`      | `id` | `id` of the comment to delete | required |

### Editing a comment
Edits the message of a comment
  
`PATCH /api/comments/:id`
  
Path Parameters
| Parameter | Type | Description                   | Notes    |
|-----------|------|-------------------------------|----------|
| `id`      | `id` | `id` of the comment to delete | required |

  
Body Parameters
| Parameter   | Type               | Description                                 | Notes    |
|-------------|--------------------|---------------------------------------------|----------|
| `body`      | non-empty `string` | message `body` of the comment being created | required |


## Products
Endpoints for the `Products` resource
* Searching for a product: `GET /api/products/:keyword`

Path Parameters
| Parameter | Type      | Description                                                     | Notes    |
|-----------|-----------|-----------------------------------------------------------------|----------|
| `keyword` | `keyword` | `keyword` that must appear in the product you are searching for | required |

## ProductLikes
Endpoints for the `ProductLikes` resource: 
* Liking a product: `POST /api/products/:id/likes`
* Unliking a product: `DELETE /api/products/:id/likes`
* Getting the total number of likes from a product: `GET /api/products/:id/likes`

### Liking a Product
Creates a like between the current user and the specified product that the user has not yet liked
  
`POST /api/products/:id/likes`
  
Path Parameters
| Parameter | Type | Description                            | Notes    |
|-----------|------|----------------------------------------|----------|
| `id`      | `id` | `id` of the product that you will like | required |


### Unliking a Product
Deletes a like between the current user and the specified product that the user has liked
  
`DELETE /api/products/:id/likes`
  
Path Parameters
| Parameter | Type | Description                              | Notes    |
|-----------|------|------------------------------------------|----------|
| `id`      | `id` | `id` of the product that you will unlike | required |

### Getting the total number of likes from a product
Retrieves the number of likes that this product has received
  
`GET /api/products/:id/likes`
  
Path Parameters
| Parameter | Type | Description          | Notes    |
|-----------|------|----------------------|----------|
| `id`      | `id` | `id` of the product  | required |

## CommentLikes
Endpoints for the `CommentLikes` resource:
* Liking a comment: `POST /api/comments/:id/likes`
* Unliking a comment: `DELETE /api/comments/:id/likes`
* Getting the total number of likes from a comment: `GET /api/comments/:id/likes`

### Liking a Comment
Creates a like between the current user and the specified product that the user has not yet liked
  
`POST /api/comments/:id/likes`
  
Path Parameters
| Parameter | Type | Description                            | Notes    |
|-----------|------|----------------------------------------|----------|
| `id`      | `id` | `id` of the comment that you will like | required |

### Unliking a Comment
Deletes a like between the current user and the specified comment that the user has not yet liked
  
`DELETE /api/comments/:id/likes`
  
Path Parameters
| Parameter | Type | Description                              | Notes    |
|-----------|------|------------------------------------------|----------|
| `id`      | `id` | `id` of the comment that you will unlike | required |

### Getting the total number of likes from a Comment
Retrieves the total number of likes that the specified comment has
  
`GET /api/comments/:id/likes`
  
Path Parameters
| Parameter | Type | Description          | Notes    |
|-----------|------|----------------------|----------|
| `id`      | `id` | `id` of the comment  | required |
