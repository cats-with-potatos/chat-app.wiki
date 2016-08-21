### Notes:
* Ignore the `public` folder - that's the "compiled" code for the frontend. You'll want to look / edit at code from the `frontend/app` folder.


### app.js
Contains the application initialization code and the top-level controller. Typically should be very small (<100 lines), even in 100k+ lines front-ends. Contains logic that doesn't really fit anywhere else as well as application configuration stuff.
* `.constant('baseImagePath', '/images/')` - creates a variable with a path prefix so if you need to refer to images in code, you don't litter it with relative file paths.
* `.config(['$stateProvider', '$urlRouterProvider'....` - sets up the initial page to load, as well as declaring the use of html5 mode (using normal paths vs `#`).

### abc-controller.js
Controllers contain presentation level logic. They should be fairly small and serve mostly to wire the user interface elements to Services that do the actual business logic. Controllers are automatically created and destroyed when pages change.

### abc-directive.js
Directives are encapsulated components / widgets.

### abc-service.js
Services handle the business logic of the front-end. It also calls the server backend, handling REST communication, etc. Services are SINGLETONS.

### assets/index.html
The page that loads Angular. All other pages are inserted into this page by Angular.  

### bower
Used to manage front-end packages. Files in `bower_components` are automatically concatenated into the application's source code, so you don't have to manually include the `.js` files. You will still need to add the angular modules as dependencies to the `app.js` file if it is an angular plugin.

### layouts
A folder with some possible layouts for pages. We use `ui-router` as angular's routing library, which looks for HTML elements with the `ui-view` directive on them to place content in. We can take advantage of this and change layouts easily by using layout templates.

### npm
Used to handle launching the front-end when deployed, and managing `brunch` dependencies. `brunch` is a build tool that provides minification, live reload, file watching, etc.

### scss
The scss folder contains all CSS code. `base`, `bourbon`, and `neat` are part of the [Bourbon](http://bourbon.io/) Sass toolkit. Bourbon provides several mixins that handle web prefixes, and Neat provides a Sass grid framework.