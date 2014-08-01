### Custom routes

The ControllerLess plug-in allows you to configure specific routing overrides. 

For example, if you want to route all requests to ~/MyAccount/Details to the ShowAccount action of the BankingController you can configure ControllerLess to handle this.

### Adding a config section

'''XML
<configSections>
  <section name="controllerLessSettings" type="Anterec.ControllerLess.Configuration.RouteConfiguration, Anterec.ControllerLess"/>
</configSections>
'''