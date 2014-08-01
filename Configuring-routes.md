### Adding a config section (required)

To enable ControllerLess configuration, you will need to add a configuration section specific to the ControllerLess plug-in.

```XML
<configSections>
  <section name="controllerLessSettings" type="Anterec.ControllerLess.Configuration.RouteConfiguration, Anterec.ControllerLess"/>
</configSections>
```

### Specifying custom routes

The ControllerLess plug-in allows you to configure specific routing overrides. For example, if you want to route all requests to ~/MyAccount/Details to the ShowAccount action of the Banking view controller you can configure ControllerLess to handle this.

```XML
<controllerLessSettings>
  <routes>
    <clear />
    <add url="/MyAccount/Details" controller="Banking" action="ShowAccount "/>
  </routes>
</controllerLessSettings>  
```

If you are using ASP.NET MVC areas, you can configure routing overrides here as well.

> **Important:** The "area" attribute must be specified to configure the route for the area correctly.

```XML
<controllerLessSettings>
  <routes>
    <clear />
    <add url="/MyArea/Settings/General" area="MyArea" controller="Profile" action="ChangeSettings "/>
  </routes>
</controllerLessSettings>  
```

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