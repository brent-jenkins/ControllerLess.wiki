### ControllerLess plug-in for ASP.NET MVC

Microsoft ASP.NET MVC is arguably one of the most flexible frameworks for building modern web applications. 

However, using the default ASP.NET MVC functionality means that regardless of whether you really need server-side code for rendering each view, you must have a corresponding controller and action.

![](http://www.codeproject.com/KB/aspnet/777063/MVC_-_Standard.png)

In many cases these controllers have a single action (e.g. Index) which simply returns the view.  This has the potential to break [DRY principle](http://en.wikipedia.org/wiki/Don%27t_repeat_yourself) and adds to the maintenance cost ASP.NET MVC applications.

So how can we get around this? Wouldn't it be great if we could just have a single re-usable controller with a single action instead of creating multiple copies of the same code? 

![](http://www.codeproject.com/KB/aspnet/777063/MVC_-_ControllerLess.png)

The good news is that it's easy with the ControllerLess plug-in! And if you need a controller for a specific view or action, you can still add it in the normal way and it will work as expected.