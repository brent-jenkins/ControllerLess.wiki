### Changing the default view controller

The ControllerLess plug-in relies on a built-in generic view controller to return the corresponding views and most developers won't need to worry about this.

However, you can develop your own generic view controller(s) and configure the ControllerLess plug-in to use this as the default instead of the built-in one. 

Simply set the defaultController (and optionally the defaultAction - the built-in default action is "Index") attributes.

```XML
<controllerLessSettings defaultController="MyGenericViewController" defaultAction="DisplayView">
  <routes>
    ...
  </routes>
</controllerLessSettings>
```

### Creating your own ControllerLess view controller

The built-in generic view controller code is shown below (you can check the latest version at https://github.com/brentj73/ControllerLess). 

Additional RouteData dictionary items called "x-controller" and "x-action" are added during the processing of the request. They contain the originally requested view (controller and action) as the original values are changed so that the request can be re-routed to the built-in generic view controller.

Once the request has made it to the controller, the "x-controller" and "x-action" RouteData values need to be read to determine which view has been requested. ASP.NET MVC area information is also handled at this point, if available.

```C#
public class ControllerLessController : Controller
{
    public ActionResult Index()
    {
        var action = RouteData.Values["x-action"].ToString();
        var controller = RouteData.Values["x-controller"].ToString();
        RouteData.Values["action"] = action;
        RouteData.Values["controller"] = controller;
        if (RouteData.Values["area"] != null)
        {
            RouteData.DataTokens["area"] = RouteData.Values["area"].ToString();
        }

        return View(action);
    }
}
```

As a developer, you can either inherit from the ControllerLessController class in your own view controller(s), or you can write completely new functionality based upon your own requirements.

However you may need to include some or all of the code above to ensure that the correct view is returned from the action being called.