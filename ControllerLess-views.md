### What is a ControllerLess view?

In the scope of what we're describing here, a ControllerLess view means a request to a controller that doesn't exist.

### Example

For the following example, the project structure contains the following files and folders:

* Controllers
* Views
  * Home
    * Index.chstml
    * About.cshtml

The requests for ~/Home/Index and ~/Home/About will be re-routed through the default view controller.

[Next Page: ControllerLess actions](ControllerLess actions)