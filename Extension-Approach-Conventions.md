##Extensions##
- Define a `nectar_extension.ex` having model and route extension install steps in
- `lib/<extension_name>/nectar_extension.ex`
- Make sure the config file is referring to __nectar_dev__ as the database instead of using the default db __extension\_name_dev__. This ensures all migrations and data goes to the same db. 
- Cross-check the routes added through extensions for pipelines it must go through
- Cross-check that any `through` association added through extensions is defined before the joins association needed in it
- In Phoenix App Model Schema definition, join association is defined first and then through association
- Please note the reverse order here as while collecting, it gets the reverse order and injected into actual model schema as expected.

##ExtensionManager##

- Add the extension in dependency of extension manager. Create a file with the following modules for extending nectar. 
- To create an extension for extending ```<XYZ>``` model create a module named ```ExtensionsManager.Extend<XYZ>``` and follow the extension setup instructions.
   for example: to extend product we use a module named ExtensionsManager.ExtendProduct.
   
   ```elixir
   defmodule ExtensionsManager.ExtendProduct do
     use ExtensionsManager.ModelExtension
     use FavoriteProducts.NectarExtension, install: "product"
     # ... call the appropriate setup instructions for other extensions here.
   end	
   ```

-  To Extend the routes create a module named ```ExtensionsManager.Router``` which uses ```ExtensionsManager.RouteExtension```.for example:

  ```elixir
  defmodule ExtensionsManager.Router do
    use ExtensionsManager.RouteExtension
    #... call the appropriate setup instruction for extensions here
  end	
  ```

##User Store Application##

- Create a regular phoenix application.
- Add nectar and extensions which need to be started in dependency list of user store application. along with adding them in the application list.
- Setup a forward to Nectar.Router, wherever you want to mount the nectar store.