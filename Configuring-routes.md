### Adding a config section (required)

To enable ControllerLess configuration, you will need to add a configuration section specific to the ControllerLess plug-in.

```XML
<configSections>
  <section name="controllerLessSettings" type="Anterec.ControllerLess.Configuration.RouteConfiguration, Anterec.ControllerLess"/>
</configSections>
```

### Custom routes

The ControllerLess plug-in allows you to configure specific routing overrides. For example, if you want to route all requests to ~/MyAccount/Details to the ShowAccount action of the BankingController you can configure ControllerLess to handle this.
