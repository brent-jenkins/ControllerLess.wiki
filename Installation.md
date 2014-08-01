## Configuring the default route handler

```C#
using Anterec.ControllerLess.Mvc;

public class RouteConfig
{
	public static void RegisterRoutes(RouteCollection routes)
	{
		routes.IgnoreRoute("{resource}.axd/{*pathInfo}");

		var route = new Route(
			"{controller}/{action}/{id}",
			new RouteValueDictionary(new { controller = "Home", action = "Index", id = UrlParameter.Optional }),
			new ControllerLessRouteHandler());

		routes.Add(route);
	}
}
```

## Configuring the default route handler for MVC areas

```C#
using System.Web.Routing;
using Anterec.ControllerLess.Mvc;

public class CustomAreaRegistration : AreaRegistration 
{
	public override string AreaName 
	{
		get 
		{
			return "Custom";
		}
	}

	public override void RegisterArea(AreaRegistrationContext context) 
	{
		var route = new Route(
			"Custom/{controller}/{action}/{id}",
			new RouteValueDictionary(new { area = "Custom", controller = "Home", action = "Index", id = UrlParameter.Optional }),
			new ControllerLessRouteHandler());

		context.Routes.Add(route);
	}
}
```