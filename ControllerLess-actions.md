### What is a ControllerLess action?

In the scope of what we're talking about here, a ControllerLess action means a request to an existing controller for an action that doesn't exist.

### Example

For the following example, the project structure contains the following files and folders:

* Controllers
  * HomeController.cs
* Views
  * Home
    * Index.chstml
    * About.cshtml

The HomeController.cs file contains the following C# class:

```C#
public class HomeController : Controller
{
    // Note: There is no action for ~/Home/About

    public ActionResult Index()
    {
        return View();
    }
}
```

[Next Page: Configuring routes](Configuring routes)