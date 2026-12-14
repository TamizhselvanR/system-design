# Controllers, Errors & Routing

> ← Back to [Ruby on Rails cheat sheet](../ruby-on-rails.md)

## TL;DR

- Enterprise controller skeleton: shared `include`s (e.g. pagination), global `rescue_from`, and `before_` / `around_` / `after_action` hooks.
- Know the common status-code symbols (`:ok`, `:created`, `:unprocessable_entity`, ...) and rescue extra exceptions beyond `RecordNotFound`.
- Routing: `resources`, `namespace :api / :v1` or `scope path:` for API versioning, `shallow: true` nesting, `collection` / `member` routes, singular `resource`.

**Contents**

- [Controllers](#controllers)
  - [Most Common Rails Status Code Symbols](#most-common-rails-status-code-symbols)
  - [1. Handling More Common Global Exceptions](#1-handling-more-common-global-exceptions)
  - [2. ROUTING (RESTful Routes & Advanced Patterns)](#2-routing-restful-routes--advanced-patterns)

---

## Controllers

```rb
# ==========================================
# 1. ENTERPRISE CONTROLLERS & HOOKS
# ==========================================

class Api::V1::OrdersController < ApplicationController
  # ------------------------------------------
  # CONCERNS & ERROR HANDLING
  # ------------------------------------------
  include Pagination # Extracts shared logic (e.g., page/per_page) into a module

  # Catch errors globally to prevent 500 crashes and leak stack traces
  rescue_from ActiveRecord::RecordNotFound, with: :render_not_found

  # ------------------------------------------
  # HOOKS (FILTERS)
  # ------------------------------------------
  # Executes before the action. Halts request if it renders/redirects.
  before_action :authenticate_user!
  before_action :set_order, only: [:show, :update]

  # Skips a hook inherited from ApplicationController (e.g., for public APIs)
  skip_before_action :verify_authenticity_token, if: :json_request?

  # Wraps the action. Yields control to the action in the middle.
  around_action :track_performance

  # Executes after the action completes, before sending response.
  after_action :set_custom_headers

  # ------------------------------------------
  # ACTIONS
  # ------------------------------------------
  def create
    # SKINNY CONTROLLERS / SERVICE OBJECTS:
    # Delegate complex business logic away from the controller.
    result = CreateOrderService.call(current_user, order_params)

    if result.success?
      # SERIALIZERS: Never render raw DB records (security risk).
      render json: OrderSerializer.render(result.order), status: :created
    else
      render json: { errors: result.errors }, status: :unprocessable_entity
    end
  end

  private

  # ------------------------------------------
  # HOOK IMPLEMENTATIONS
  # ------------------------------------------
  def set_order
    @order = Order.find(params[:id]) # Triggers rescue_from if missing
  end

  def track_performance
    start_time = Time.now
    yield # Executing this yields to the actual controller action (`create`)
    duration = Time.now - start_time
    Rails.logger.info("Action took #{duration}s") # e.g., send to Datadog
  end

  def set_custom_headers
    response.headers['X-RateLimit-Remaining'] = '99'
  end

  def render_not_found
    render json: { error: 'Record not found' }, status: :not_found
  end

  # ------------------------------------------
  # STRONG PARAMETERS (SECURITY)
  # ------------------------------------------
  def order_params
    # Prevents mass-assignment vulnerabilities.
    params.require(:order).permit(
      :shipping_address,
      line_items: [:product_id, :quantity] # Permits nested arrays/objects
    )
  end
end
```

```rb
class EventsController < ApplicationController
  # 200 OK (Default - you usually don't need to specify this)
  def index
    @events = Event.all
    render :index, status: :ok # or status: 200
  end

  # 201 Created
  def create
    @event = Event.new(event_params)

    if @event.save
      render json: @event, status: :created # or status: 201
    else
      # 422 Unprocessable Entity (Standard for validation failures)
      render :new, status: :unprocessable_entity # or status: 422
    end
  end

  # 404 Not Found & 403 Forbidden
  def show
    @event = Event.find_by(id: params[:id])

    if @event.nil?
      render json: { error: "Event not found" }, status: :not_found # 404
    elsif !@event.visible_to?(current_user)
      render json: { error: "Forbidden" }, status: :forbidden # 403
    end
  end
end
```

### Most Common Rails Status Code Symbols

| **Status Code** | **Symbol** | **Common Scenario** |
| --- | --- | --- |
| **200** | `:ok` | Successful `GET` or generic success |
| **201** | `:created` | Successful `POST` creating a resource |
| **204** | `:no_content` | Successful `DELETE` returning empty body |
| **301** | `:moved_permanently` | Permanent redirect (URL changed forever) |
| **302** | `:found` | Temporary redirect (Rails default for `redirect_to`) |
| **303** | `:see_other` | Redirect after `POST`/`PUT` mutation |
| **400** | `:bad_request` | Malformed parameters or syntax |
| **401** | `:unauthorized` | User is not logged in / missing auth token |
| **403** | `:forbidden` | Logged in, but lacks permission / role |
| **404** | `:not_found` | Record or route does not exist |
| **409** | `:conflict` | Race condition or unique constraint collision |
| **422** | `:unprocessable_entity` | Model validations failed (`@model.errors`) |
| **500** | `:internal_server_error` | Uncaught exception / server crash |
| **503** | `:service_unavailable` | Maintenance mode / database pool exhausted |

### 1. Handling More Common Global Exceptions

While rescuing `ActiveRecord::RecordNotFound` is crucial, enterprise APIs frequently rescue a couple of other standard exceptions to keep responses clean and predictable:

- **`ActionController::ParameterMissing`**: Thrown when `params.require(:model)` fails. If unhandled, it triggers a 500 or 400 error. Rescuing it allows you to return a clean `{ error: "Missing required parameter" }` with a `400 Bad Request`.
- **`ActiveRecord::RecordInvalid`**: If a service or model save fails with a bang (`!`), rescuing this can automatically render model validation errors.

```rb
# Add these to your ApplicationController or API base controller:
rescue_from ActionController::ParameterMissing, with: :render_parameter_missing
rescue_from ActiveRecord::RecordInvalid, with: :render_unprocessable_entity

private

def render_parameter_missing(exception)
  render json: { error: exception.message }, status: :bad_request
end

def render_unprocessable_entity(exception)
  render json: { errors: exception.record.errors.full_messages }, status: :unprocessable_entity
end
```

### 2. ROUTING (RESTful Routes & Advanced Patterns)

```rb
# config/routes.rb
Rails.application.routes.draw do
  # ------------------------------------------
  # BASIC CRUD & NAMESPACES
  # ------------------------------------------
  # Generates 7 standard REST routes (index, show, new, create, edit, update, destroy)
  resources :users

  # Namespacing (URL: /api/v1/users, Controller: Api::V1::UsersController)
  namespace :api do
    namespace :v1 do
      resources :users
    end
  end
  
  # if need to use same controller 
  scope path: '/api/v1' do
    # URL: /api/v1/users
    # Controller: UsersController (Same as above)
    resources :users
  end

  # ------------------------------------------
  # NESTED ROUTES & SHALLOW NESTING
  # ------------------------------------------
  # Bad: Deep nesting leads to clunky URLs (/publishers/1/magazines/2/photos/3)
  # Good: Shallow nesting keeps IDs concise. Member actions don't need the parent ID.
  resources :articles, shallow: true do
    resources :comments
    # Generates:
    # index, new, create -> /articles/:article_id/comments
    # show, edit, update, destroy -> /comments/:id (Clean, no article_id in URL)
  end

  # ------------------------------------------
  # CUSTOM ACTIONS (COLLECTION VS. MEMBER)
  # ------------------------------------------
  resources :orders do
    collection do
      # Acts on the entire collection. URL: GET /orders/export
      get :export
    end

    member do
      # Acts on a specific record. URL: POST /orders/:id/cancel
      post :cancel
    end
  end

  # ------------------------------------------
  # SINGULAR RESOURCES
  # ------------------------------------------
  # No :id in the URL. Perfect for current_user concepts (profiles, settings).
  # URL: GET /profile, PATCH /profile (Notice it is `resource`, not `resources`)
  resource :profile

  # ------------------------------------------
  # ROUTING CONCERNS (DRY ENTERPRISE ROUTES)
  # ------------------------------------------
  # Define reusable blocks for nested routes shared across multiple resources.
  concern :commentable do
    resources :comments, only: [:index, :create]
  end

  resources :posts, concerns: :commentable
  resources :videos, concerns: :commentable

  # ------------------------------------------
  # CONSTRAINTS & CATCH-ALLS
  # ------------------------------------------
  # Route based on subdomains or custom logic
  constraints subdomain: 'admin' do
    resources :dashboard
  end

  # Advanced constraint via Lambda (e.g., restricting access by IP)
  namespace :admin, constraints: ->(req) { req.remote_ip == '192.168.1.1' } do
    resources :settings
  end
  
  # Permanent (301) or Temporary (302) redirection directly inside routes.rb
	get '/legacy_profile', to: redirect('/profile')

	# Dynamic redirection using request parameters
	get '/users/:username/feed', to: redirect('/profiles/%{username}')
end
```

## Related

- [REST API design & status codes](../../fundamentals/api-design.md)
- [JWT, CORS & CSRF](../../fundamentals/security-auth.md)
