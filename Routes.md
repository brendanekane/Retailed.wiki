`namespace :api defaults {format: :json} do`
  `resources :users only: [:create]`
  `resources :products only: [:create, :update, :destroy, :show, :index]`
  `resource :session only: [:create, :destroy]`
`end `