# Backend Routes

### Static Pages
* GET /

### Users
* GET /api/users
* POST /api/users
* GET /api/users/:id
* PATCH /api/users/:id
* PUT /api/users/:id
* GET /api/users/:user_id/products

### Session
* POST /api/session
* DELETE /api/session

### Products
* GET /api/products
* POST /api/products
* GET /api/products/:id
* PATCH /api/products/:id
* PUT /api/products/:id
* DELETE /api/products/:id

### Product Photos
* POST /api/products/:product_id/product_photos
* GET /api/products/:product_id/product_photos/:id

### Cart Items
* GET /api/cart_items/:id
* DELETE /api/cart_items/:id

# Frontend Routes
* /  -  homepage, product index, login/signup modal
* /users/:id - user profile
* /users/myitems - user items
* /users/settings - user settings
* /products/:product_id - product page
* /sell - sell page
* /cart - cart page
