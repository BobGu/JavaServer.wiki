#Request Object

To customize how we handle requests using this server, it is important to know the properties of the Request object.

`request.getfullRequest()`
Is the full HTTP request, including headers and the body of the request.

`request.getPath()`
Returns us anything after the root of the url.  So for instance if the root were `localhost:5000` the path would be `/` for the root.  A request for `localhost:5000/foobar` and the path would be `/foobar`

`request.getHttpVerb()`
Returns us the HTTP method used for the request.

`request.getParameters()`
Returns us the body of the request or it will return any parameters used after a query in the URL.  For instance if someone requested the following `localhost:5000/foobar?name=robert` this method would return `name=robert`, it also will decode any special characters passed in using percent decoding.

`request.getAuthroization()`
If someone makes a request requiring authorization, this method will return the base64 encoded string.
