**Extension Philosophy revolves around Elixir umbrella app** with apps categorized as
- nectar
  - e-commerce model and resources
- extensions_manager
  - DSL for Model, Route Extension and consolidate extensions for Nectar
- extensions
  - 3rd Party code to add / enhance Nectar features
  - e.g. favorite_products
- user_app (no currently implemented in this approach but can be easily added)
  - Setup a forward to Nectar.Router

Dependency Graph
================

Please refer below for dependency graph between various apps in umbrella

nectar => extensions_manager => extensions (e.g. favorite_products)

Extensions Manager
==================

Regular Mix project with
- special macros to provide a DSL to extend schema, inject functions in Nectar Models and add routes in Nectar Router
- help consolidate extensions to be available to extend Nectar
- knowledge of all registered extensions

#### Model Extension

- [lib/extensions_manager/nectar_extender.ex](https://github.com/vinsol/nectarcommerce/blob/extension/approach-1/apps/extensions_manager/lib/extensions_manager/nectar_extender.ex)
  - Checks whether an extension is available for given model
  - hooks the defined module extension if available else extends fallback `DefaultExtend` Module
  - e.g. for Product Module, would expect ExtendProduct to be present and use it for Extension

- [lib/extensions_manager/model_extension.ex](https://github.com/vinsol/nectarcommerce/blob/extension/approach-1/apps/extensions_manager/lib/extensions_manager/model_extension.ex)
  - Provides a DSL to extend Model schema present in Nectar App and inject support functions in Model
  - Model Schema extension
    - add_to_schema(schema_change, name, type, options)
    - schema_change can be a field in Model or an association

        ```elixir
        add_to_schema(:has_many, :liked_by, through: [:likes, :user])
        add_to_schema(:has_many, :likes, FavoriteProducts.UserLike, [])
          ```
  - Inject Model functions

      ```elixir
      include_method do
        def liked_products(model) do
          from like in assoc(model, :likes),
          preload: [:liked_products]
        end
      end
      ```

#### Router Extension

- [lib/extensions_manager/router_extension.ex](https://github.com/vinsol/nectarcommerce/blob/extension/approach-1/apps/extensions_manager/lib/extensions_manager/router_extension.ex)
  - Provides a DSL to add routes in Nectar App as needed by extension

        ```elixir
        define_route do
          scope "/", FavoriteProducts do
            pipe_through [:browser, :browser_auth] # Use the default browser stack
            resources "/favorites", FavoriteController, only: [:index, :create, :delete]
          end
        end
        ```


#### Install / Hook Extensions to Nectar

- [lib/extensions_manager/install_extensions.ex](https://github.com/vinsol/nectarcommerce/blob/extension/approach-1/apps/extensions_manager/lib/extensions_manager/install_extensions.ex)
  - Provides an interface for extensions to talk to Nectar and convey their requests of schema_changes and function_inclusions
  - Provides an interface for extensions to add routes in Nectar Router

    ```elixir
    defmodule ExtensionsManager.ExtendProduct do
      use ExtensionsManager.ModelExtension
      use FavoriteProducts.NectarExtension, install: "products"
    end

    defmodule ExtensionsManager.ExtendUser do
      use ExtensionsManager.ModelExtension
      use FavoriteProducts.NectarExtension, install: "users"
    end

    defmodule ExtensionsManager.Router do
      use ExtensionsManager.RouterExtension
      use FavoriteProducts.NectarExtension, install: "router"
    end
    ```

- mix.exs
  - add extensions as dependency in `deps`

      ```elixir
      defp deps do
        [{:favorite_products, in_umbrella: true}]
      end
      ```

Nectar
======

_**Changes in Nectar to enable and hook the extensions through `extensions_manager`**_

- [web/web.ex](https://github.com/vinsol/nectarcommerce/blob/extension/approach-1/apps/nectar/web/web.ex)
  - model definition is enhanced to include `use Extensions` to enable the discovery of extensions through `extensions_manager`
  - router definition is enhanced to be aware of more routes as registered in `ExtensionsManager.Router` through `extensions_manager`

      ```elixir
      defmodule Nectar.Web do
        def model do
          quote do
            ...
            use ExtensionsManager.NectarExtender
            ...
          end
        end

        def router do
          quote do
            ...
            require ExtensionsManager.Router
            ...
          end
        end
      end
      ```

- Schema block/definition in all models will have `extensions` function to help extend schema from extensions

    ```elixir
    defmodule Nectar.Product do
      ...
      schema "products" do
        ...
        extensions
        timestamps
      end
      ...
    end
    ```

- [web/router.ex](https://github.com/vinsol/nectarcommerce/blob/extension/approach-1/apps/nectar/web/router.ex)
  - Mounts registered routes from extensions using `ExtensionsManager.Router.mount`

      ```elixir
      defmodule Nectar.Router do
        ...
        ExtensionsManager.Router.mount
      end
      ```

Sample Extension - Favorite Products
====================================

Extensions are created as regular Phoenix Apps with one exception to have an extra file `lib/favorite_products/nectar_extension.ex` which defines model and route extension install steps using the DSL provided by Extensions Manager

All the other files as needed in model, controller, views, templates, migrations are added & worked upon as in any regular phoenix project

Favorite Products Extension needs
- Model
  - a join table to store user favorited products
  - put in `web/models`
- Migration to create new joins table with user_id and product_id
  - put in `priv/repo/migrations`
- Product and User Model Schema Extension to inject associations to be aware of likes_join table
  - Refer [here](#product-and-user-model-schema-extension-to-inject-associations-to-be-aware-of-likes_join-table)
- User Facing Favorite Controller
  - shows user favorite products
  - allows mark / unmark product as favorite
  - put in `web/controllers`, `web/views`, `web/templates`
- Admin Facing Favorite Controller
  - show all favorited products
  - shows users who favorited particular product
  - put in `web/controllers/admin`, `web/views/admin`, `web/templates/admin`
- Routes to Expose User / Admin Facing Favorite Controller
  - Refer [here](#product-and-user-model-schema-extension-to-inject-associations-to-be-aware-of-likes_join-table)

## [Show Nectar Layout](https://github.com/vinsol/nectarcommerce/pull/48/commits/6b448d9b3c860c1b70067948294a73e0490a0cb7)

- defdelegate to Nectar.LayoutView helps

```elixir
defmodule FavoriteProducts.LayoutView do
   use FavoriteProducts.Web, :view
  defdelegate render(template, assigns), to: Nectar.LayoutView
end
```

## [Use Nectar Routes in Extension](https://github.com/vinsol/nectarcommerce/pull/48/commits/df5694fa27b3f18c778d3d63a5a25feb6bf0db12)

- Define an alias for Nectar.Router.Helpers and use it to Access Routes in Nectar

```elixir
alias Nectar.Router.Helpers, as: NectarRoutes

# Access routes as NectarRoutes.favorite_path(conn, :index)
```

## Product and User Model Schema Extension to inject associations to be aware of likes_join table

- Extension must define the install steps
  - schema_changes
  - support functions
  - routes to be registered with full scope mentioning pipelines to be used
- Don't forget to include `favorite_products` as umbrella dependency to `extensions_manager`


```elixir
# lib/favorite_products/nectar_extension.ex
# Add it next to endpoint.ex under phoenix app lib folder

defmodule FavoriteProducts.NectarExtension do

  defmacro __using__([install: install_type]) do
    do_install(install_type)
  end

  defp do_install("router") do
    quote do
      define_route do
        scope "/", FavoriteProducts do
          ## Do not forget to add the pipelines request should go through
          pipe_through [:browser, :browser_auth]
          resources "/favorites", FavoriteController, only: [:index, :create, :delete]
        end

        scope "/admin", FavoriteProducts.Admin, as: :admin do
          ## Do not forget to add the pipelines request should go through
          ## Note the `admin_browser_auth` pipeline instead of `browser_auth`
          pipe_through [:browser, :admin_browser_auth]
          resources "/favorites", FavoriteController, only: [:index] do
            get "/users", FavoriteController, :users
          end
        end
      end
    end
  end

  defp do_install("products") do
    quote do
      ## In Phoenix App Model Schema definition, join association is defined first and then through association
      ## Please note the reverse order here as while collecting, it gets the reverse order and
      ## injected into actual model schema as expected .. tricky huhh !!
      add_to_schema(:has_many, :liked_by, through: [:likes, :user])
      add_to_schema(:has_many, :likes, FavoriteProducts.UserLike, [])
      include_method do

        def like_changeset(model, params \\ :empty) do
          model
          |> cast(params, ~w(), ~w())
          |> cast_assoc(:likes) # will be passed the user id here.
        end

        def liked_by(model) do
          from like in assoc(model, :liked_by)
        end
      end
    end
  end

  defp do_install("users") do
    quote do
      add_to_schema(:has_many, :liked_products, through: [:likes, :product])
      add_to_schema(:has_many, :likes, FavoriteProducts.UserLike, [])
      include_method do

        def liked_products(model) do
          from like in assoc(model, :liked_products)
        end
      end
    end
  end
end
```

### POC

Run `cd apps/nectar && iex -S mix phoenix.server` and try

- Confirming Model Schema Extension, associations
  - alias Nectar.Repo; alias Nectar.User; alias Nectar.Product;
  - Add an entry in user_likes join table manually for valid product and user
    - c = FavoriteProducts.UserLike.changeset(%FavoriteProducts.UserLike{}, %{"user_id" => u.id, "product_id" => p.id})
    - Nectar.Repo.insert!(c)
  - Change the User and Product id as available in DB
  - u = Repo.get(User, 1) |> Repo.preload([:liked_products])
  - p = Repo.get(Product, 1) |> Repo.preload([:liked_by])

- Hit through Browser `http://localhost:4000/favorites`

    ```
    iex(4)> [info] GET /favorites
    [debug] Processing by FavoriteProducts.FavoriteController.index/2
      Parameters: %{}
      Pipelines: [:browser, :browser_auth]
    [info] Sent 200 in 329µs
    ```

##Refer working favorite_products extension code [here](https://github.com/vinsol/nectarcommerce/pull/48)##

##Installation Instructions##

1. The current code base is configured to use postgres. Please see the adapter configuration in /apps/favorite_products/config/dev.exs more details, Please see [here](https://github.com/vinsol/nectarcommerce#getting-started) on how to configure nectar.
2. Once configuration is complete. run ```mix deps.get && mix clean && mix compile``` from root of the umbrella project.
3. Then migrate the code by running ```mix ecto.migrate -r Nectar.Repo``` then ```mix ecto.migrate -r FavoriteProducts.Repo```.
4. Seed the data with ```mix run apps/nectar/priv/repo/seeds.exs```.
5. Change directory to ```cd apps/nectar``` and run ```npm install``` and ```bower install```.
5. And start the phoenix server with ```mix phoenix.server ```.
6. Visit localhost:4000/favorites to see the extension in action.
