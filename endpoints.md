Addis Eats API – Endpoint Design

API Version

"/api/v1"

Method| Endpoint| Purpose| Success Code| Failure Code
GET| "/api/v1/restaurants"| Retrieve a list of restaurants.| 200| 500
GET| "/api/v1/restaurants/:id"| Retrieve details of a specific restaurant.| 200| 404
POST| "/api/v1/restaurants"| Create a new restaurant.| 201| 400
GET| "/api/v1/restaurants/:id/menus"| Retrieve menu items of a restaurant.| 200| 404
GET| "/api/v1/menus"| Retrieve all menu items with optional filters.| 200| 500
POST| "/api/v1/menus"| Create a new menu item.| 201| 400
GET| "/api/v1/orders"| Retrieve the authenticated user's orders.| 200| 401
GET| "/api/v1/orders/:id"| Retrieve details of a specific order.| 200| 404
POST| "/api/v1/orders"| Create a new customer order.| 201| 400
PATCH| "/api/v1/orders/:id"| Update the status of an order.| 200| 404
POST| "/api/v1/payments"| Create a payment for an order.| 201| 400
GET| "/api/v1/payments/:id"| Retrieve details of a payment.| 200| 404
POST| "/api/v1/auth/register"| Register a new user account.| 201| 409
POST| "/api/v1/auth/login"| Authenticate a user and create a session.| 200| 401
POST| "/api/v1/auth/logout"| Log out the authenticated user.| 200| 401

API Design Rules

- All endpoints are versioned under "/api/v1".
- Collection names use plural nouns.
- Identifiers are placed in the URL path.
- Filters are placed in the query string.
- HTTP methods describe the action.
- "201 Created" is used when a resource is created.
- "400 Bad Request" is used for invalid input.
- "401 Unauthorized" is used when authentication is required.
- "404 Not Found" is used when a resource does not exist.
- "409 Conflict" is used when a resource conflicts with existing data.
- "500 Internal Server Error" is used for unexpected server errors, not invalid input.
