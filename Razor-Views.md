In order to use Concrete Models easily in your Razor Views you can inherit from the generic ConcreteViewPage, passing in a Type that was created by Concrete.

    @inherits ConcreteContentTypes.Core.ViewTemplates.ConcreteViewPage<BlogPostRepository>

This will then give you a strongly typed Model property of type BlogPostRepository.

_The type argument must be a class that inherits from the Concrete [UmbracoContent](https://github.com/DaveGreasley/ConcreteContentTypes/wiki/UmbracoContent-class) class._

The ConcreteViewPage inherits itself from the UmbracoTemplatePage which means you still have access to the same properties you would in a standard Umbraco razor view.

**Note:** All Concrete model classes have a property called Content which is the IPublishedContent item they are wrapping which means that Model.Content will still give access to the IPublishedContent object.
