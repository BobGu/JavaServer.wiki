We can customize how our server handles requests by using the configuration class.

First we would create a Configuration instance in our own project by calling something like this `Configuration config = new Configuration`

By default the port number is set to 5000 but we can change that by calling `config.setPort(int portNumber)` and passing in a new port number

#Controller

We have to implement an interface called controller.  This is responsible for handling the request and needs to implement the method `handle(Request request)` which takes a request object, we can then customize the response behavior any way we wish.  The response needs to be sent back using a byte array `byte[]`.  We should follow HTTP conventions when sending the response back.  

#Response codes
We have access to some of the most used HTTP response hzeaders by using the `HttpStatus` enums class. `OKAY, NOT_FOUND, REDIRECT, METHOD_NOT_ALLOWED, NOT_AUTHORIZED, PARTIAL_CONTENT, NO_CONTENT'  