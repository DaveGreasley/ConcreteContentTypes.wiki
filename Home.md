ConcreteContentTypes is a package for the Umbraco CMS that will generate a strongly typed model based on Content Types. It will write C# classes for all of your Content Types when you save or create a new Content Type.

The models are designed to be used for all CRUD operations and in all contexts: Views, SurfaceControllers and UmbracoApiControllers. As such they do not inherit from the Umbraco RenderModel nor do they implement IPublishedContent; they are wrappers around an IPublishedContent object but they are also aware of IContent so as to be able to perform the Create, Update and Delete operations. 

The models will attempt to strongly type properties wherever possible and support all basic Umbraco Property Editors. Future updates to the package are planned to include support for other third party property editors. Requests for such updates can be made on the [issue tracker](https://github.com/DaveGreasley/ConcreteContentTypes/issues).

The models are generated using T4 templates, but do not require a Visual Studio plugin. Simply install the Package, save any Content Type and the C# files will be created. 

The following pages will break down the functionality and usages of the models and explain the thinking behind their design:

* Create - Using the models for content creation
* Read - Using the models to display content
* Update - Using the models to update content
* Delete - Using the models to delete content

