ConcreteContentTypes is a package for the Umbraco CMS that will generate strongly typed models based on Content Types and Media Types.

The models are designed to be used for all CRUD operations and in all contexts: Views, SurfaceControllers, RenderMvcControllers and UmbracoApiControllers. As such they do not inherit from the Umbraco RenderModel or PublishedContentModel classes, they are simply wrappers around an IPublishedContent.

The models will attempt to strongly type properties wherever possible and support all standard Umbraco Property Editors. Future updates to the package are planned to include support for other third party property editors. Requests for such updates can be made on the [issue tracker](https://github.com/DaveGreasley/ConcreteContentTypes/issues).

The models are generated using T4 templates, but do not require a Visual Studio plugin. Simply install the Package, save any Content or Media Type and the C# files will be created. 

Please read the Getting Started section below, specifically the [Basic Configuration](https://github.com/DaveGreasley/ConcreteContentTypes/wiki/Basic-Configuration) page. There isn't much to set up but this will make your life easier!

---------------

### Installation

The easiest way to install is via nuget:

    Install-Package ConcreteContentTypes -Pre


You will need the -pre switch at the moment as it is still in pre-release version.

The [Releases](https://github.com/DaveGreasley/ConcreteContentTypes/releases) page contains all available releases.

### Demo
If you clone the repository you will find the source code and an example site:
* ConcreteContentTypes.Sandbox - This is a Umbraco 7.2.4 installation based on the Fanoe starter kit that I have modified to use Concrete models.   
**Admin Username: admin, Password: password**

### Getting started
* [Basic Configuration](https://github.com/DaveGreasley/ConcreteContentTypes/wiki/Basic-Configuration)
* [Generating models](https://github.com/DaveGreasley/ConcreteContentTypes/wiki/Generating-Models)

### Usage
* [Creating an instance of a model](https://github.com/DaveGreasley/ConcreteContentTypes/wiki/Creating-an-instance-of-a-Model)
* [Razor views](https://github.com/DaveGreasley/ConcreteContentTypes/wiki/Razor-Views)
* [WebApi Controllers](https://github.com/DaveGreasley/ConcreteContentTypes/wiki/WebApi-Controllers)
* [Surface Controllers](https://github.com/DaveGreasley/ConcreteContentTypes/wiki/Surface-Controllers)
* [Hijacked Route Controller](https://github.com/DaveGreasley/ConcreteContentTypes/wiki/Hijacked-Route-Controller)

### Info
* [Basic Property Types](https://github.com/DaveGreasley/ConcreteContentTypes/wiki/Basic-Property-Types)
* [Saving, Creating and Updating Content](https://github.com/DaveGreasley/ConcreteContentTypes/wiki/Saving,-Updating-and-Deleting-Content)
* [Model validation and Meta data](https://github.com/DaveGreasley/ConcreteContentTypes/wiki/Model-Validation-and-Meta-Data)
* [Extending the Models](https://github.com/DaveGreasley/ConcreteContentTypes/wiki/Extending-the-Models)
* [Grid Content](https://github.com/DaveGreasley/ConcreteContentTypes/wiki/Grid-Content)
* [Multi Node Tree Picker](https://github.com/DaveGreasley/ConcreteContentTypes/wiki/Multi-Node-Tree-Picker)
* [Content Picker](https://github.com/DaveGreasley/ConcreteContentTypes/wiki/Content-Picker)
* [Children](https://github.com/DaveGreasley/ConcreteContentTypes/wiki/Children)
* [Model Base Classes](https://github.com/DaveGreasley/ConcreteContentTypes/wiki/Model-Base-Classes)

### Supported Third Party Packages
* [Nested Content](https://github.com/DaveGreasley/ConcreteContentTypes/wiki/Nested-Content)
* [Linq to Examine](https://github.com/DaveGreasley/ConcreteContentTypes/wiki/Linq-to-Examine)
* [Mentor Web Blocks](https://github.com/DaveGreasley/ConcreteContentTypes/wiki/Mentor-Web-Blocks)
* [Angular Google Maps](https://github.com/DaveGreasley/ConcreteContentTypes/wiki/Angular-Google-Maps)
* [RJP Multi Url Picker](https://github.com/DaveGreasley/ConcreteContentTypes/wiki/RJP-Multi-Url-Picker)
* [More!](https://github.com/DaveGreasley/ConcreteContentTypes/wiki/More-Third-Party-Package-Support)

### Inner workings and Extending Concrete
* [Configuration](https://github.com/DaveGreasley/ConcreteContentTypes/wiki/Configuration)
* Adding new property editors to Concrete
* Changing how concrete writes a property editor.