namespace :api defaults {format: :json} do
  resources :users only: [:create]
  resources :products only: [:create, :update, :destroy, :show, :index]
  resource :session only: [:create, :destroy]
end

#Backend Routes
### Users
* POST /api/users

### Products
* POST /api/products
* PATCH /api/products/:id
* DELETE /api/products/:id
* GET /api/products/:id
* GET /api/products

### Session
* POST /api/session
* DELETE /api/session