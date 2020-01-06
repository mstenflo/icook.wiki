## Frontend Routes
Our components are organized as follows
* `Root`
    * `App`
        * `NavBar`
        * (main content)
        * `Footer`

The following routes, defined in App, will render within the main content

* `/`
    * `Splash`
* `/login`
    * `SessionForm`
* `/signup`
    * `SessionForm`
* `/users/:userId`
    * `ProfileComponent`
    * `RecipeIndex`
        * `RecipeIndexItem`
* `/recipes/new`
    * `RecipeForm`
* `/recipes/:recipeId`
    * `RecipeShow`
* `/recipes/:recipeId/edit`
    * `RecipeForm`