### Installing

The easiest way to install the ControllerLess plug-in is by downloading and installing the package [using Nuget package manager](https://www.nuget.org/packages/ControllerLess).

Alternatively, you can manually download the latest release directly from the [ControllerLess release page at Github](https://github.com/brentj73/ControllerLess/releases) then add a reference in your ASP.NET MVC project to the Anterec.ControllerLess.dll library from Visual Studio.

### Configuration

Once you have the Anterec.ControllerLess.dll library referenced in your ASP.NET MVC project, all you need to do is modify your route configuration to set the default route handler.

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

#### Support for areas (optional)

To enable support for MVC areas, you just need to configure the default route handler for each area that you want to support.

> **Important:** The "area" attribute must be specified in the RouteValueDictionary used to configure the route for the area.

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

[Next: How it works](https://github.com/BrentDotNet/ControllerLess/wiki/How-it-works)
