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

[Express API](http://expressjs.com/en/4x/api.html#req.baseUrl)

The URL path on which the applet is mounted. Unlike [Applet.configuration.applet.path](API_Applet_Configuration#path) which can contain wild cards, baseURL contains the requested value.
e.g. If Applet.configuration.applet.path contains ``/gre+t``, and a request is made to ``/greet/hello.html``
request.applet.configuration.applet.path will contain ``/gre+t``, while baseURL will contain
``/greet``.

#### body
_Type_: Object<string,string>

[Express API](http://expressjs.com/en/4x/api.html#req.body)

Contains key-value pairs of data submitted in the request body. By default, it is undefined, and is populated when you use body-parsing middleware.

#### cookies
_Type_: Object<string,string>

[Express API](http://expressjs.com/en/4x/api.html#req.cookies)

When using cookie-parser middleware, this property is an object that contains cookies sent by the request. If the request contains no cookies, it defaults to {}.

#### fresh
_Type_: boolean

[Express API](http://expressjs.com/en/4x/api.html#req.fresh)

Indicates if whether the request is "fresh".

#### hostname
_Type_: string

[Express API](http://expressjs.com/en/4x/api.html#req.hostname)

Contains the hostname derived from the ``Host`` HTTP header.

#### ip
_Type_: string

[Express API](http://expressjs.com/en/4x/api.html#req.ip)

Contains the remote IP address of the request.

#### ips
_Type_: Array<string>

[Express API](http://expressjs.com/en/4x/api.html#req.ips)

Contains an array of IP addresses specified in the ``X-Forwarded-For`` request header, or an empty array.

#### method
_Type_: string

[Express API](http://expressjs.com/en/4x/api.html#req.method)

Contains a string corresponding to the HTTP method of the request.

#### originalUrl
_Type_: string

[Express API](http://expressjs.com/en/4x/api.html#req.originalUrl)

Contains the original request URL. This allows you to rewrite [req.url](#url) for internal routing.

#### params
_Type_: Object<string,string>

_Default_: {}

[Express API](http://expressjs.com/en/4x/api.html#req.params)

This property is an object containing properties mapped to the named route "[parameters](http://expressjs.com/en/guide/routing.html#route-parameters)".

Route parameters are especially helpful in generating "friendly" URLs. If a route is configured as follows:
````
router.get('/users/:userid', (req, res, next) => {
    ...
});
````
Then a request to ``/users/4532`` will be populate the parameters object with ``{ "userid": "4532" }``. This format is cleaner for your users than ``/users?userid=4532``

#### path
_Type_: string

[Express API](http://expressjs.com/en/4x/api.html#req.path)

Contains the path part of the request URL.

#### protocol
_Type_: string

[Express API](http://expressjs.com/en/4x/api.html#req.protocol)

Contains the request protocol string.

#### query
_Type_: Object<string,string>

_Default_: {}

[Express API](http://expressjs.com/en/4x/api.html#req.query)

This property is an object containing a property for each query string parameter in the route. If there is no query string, it is the empty object, {}.