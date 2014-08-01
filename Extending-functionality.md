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