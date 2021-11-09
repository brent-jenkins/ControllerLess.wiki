### The default ASP.NET MVC request process

**Important:** We're only interested in the request handling and are specifically looking at the ProcessRequest method of the default HttpHandler object. Any other areas are not covered here.

In a standard, out-of-the-box ASP.NET MVC application, the default route handler is already configured to handle all HTTP requests. An overview of what happens here is as follows:

* Get the current controller factory
* Create an instance (using the controller factory) of the appropriate controller. The controller required is defined by the request.
* If the controller has been created (i.e. it exists), use the controller to execute the request (process the action).
* If the controller doesn't exist then an exception will be thrown here.
* When finished, release the controller.

### Extending the default process

So now that we understand the basics of how a request is routed through to a controller, what if we take this process and extend it just a little?

* Get the current controller factory
* Create an instance (using the controller factory) of the appropriate controller. The controller required is defined by the request.
* If the controller has been created (i.e. it exists), use the controller to execute the request (process the action).
* If the controller doesn't exist then ~~an exception will be thrown here~~ we catch the exception.
  * We copy the original "action" data from RouteData and store it back into the RouteData as "x-action".
  * We change the "action" data to be our default action (e.g. Index).
  * We swap the requested controller for our default controller.
  * Create an instance (using the controller factory) of the default controller.
  * Use the default controller to execute the request (process the action).
    * In the default controller, we look-up the RouteData values for "x-action" and "controller" to return the originally requested view.
* When finished, release the controller.

This means that where you have a controller and an action, everything works just as it did before. 

Crucially, when you don't want to add a controller or action the request gets re-routed to the default controller and action instead.

[Next Page: ControllerLess views](ControllerLess-views)