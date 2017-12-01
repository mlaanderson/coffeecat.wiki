## CoffeeCat API - Request Class

The Request class extends the [Express Request](http://expressjs.com/en/4x/api.html#req) class
by adding additional properties.

## Properties
#### applet
_Type_: [Applet](API_Applet)

This property holds a reference to the CoffeeCat applet to which this request has been routed.

## Inherited Properties
#### app
_Type_: [Express.Application](http://expressjs.com/en/4x/api.html#app)

[Express API](http://expressjs.com/en/4x/api.html#req.app)

This property holds a reference to the instance of the Express application that is using the applet middleware. This is the same reference returned from ``applet.app``

#### baseUrl
_Type_: string

[Express API](http://expressjs.com/en/4x/api.html#req.body)

The URL path on which the applet is mounted. Unlike [Applet.configuration.applet.path](API_Applet_Configuration#path) which can contain wild cards, baseURL contains the requested value.
e.g. If Applet.configuration.applet.path contains ``/gre+t``, and a request is made to ``/greet/hello.html``
request.applet.configuration.applet.path will contain ``/gre+t``, while baseURL will contain
``/greet``.

