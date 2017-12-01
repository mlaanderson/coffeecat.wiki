## CoffeeCat API - Applet Class

An applet class extends the [coffeecat-applet](https://github.com/mlaanderson/coffeecat-applet) class. The coffeecat-applet class modifies the [request object](API_Request).

## Properties
#### app
_Type_: [Express.Application](http://expressjs.com/en/4x/api.html#app)

Returns the express application for the container. This is used by the server to associate the
application with the path.

#### configuration
_Type_: [applet_configuration](API_Applet_Configuration)

Returns the configuration for this applet.

## Methods
#### setViewEngine(engine: string): void
_engine_: The module name for the template engine to use.

Equivalent to ``this.app.set('view engine', engine);`` from [Express](http://expressjs.com/en/4x/api.html#app.set)

#### setViewPath(root: string): void
_path_: The path to search for templates.

Equivalent to ``this.app.set('views', root);`` from [Express](http://expressjs.com/en/4x/api.html#app.set)

#### setStaticContentPath(root: string, config: express.static-options): void
_root_: The path to search for static content
_config_: [express.static-options](http://expressjs.com/en/4x/api.html#express.static)

Equivalent to ``this.app.use(express.static(root, config));`` from [Express](http://expressjs.com/en/4x/api.html#express.static)

#### setSession(engine: string, ...args: any): void
_engine_: The module name for the session engine to use.
_args_: Additional arguments to pass to the session engine.

Equivalent to ``this.app.use(_engine_(_args_));``. 

**Example**
````
this.setSession('express-session', {
    secret: '95f0d5bd-b3aa-482d-8469-b6ee04776d8a',
    resave: false,
    saveUninitialized: true,
    cookie: { 
        secure: true,
        path: this.configuration.applet.container
    }
});
````