In order to use Concrete Models easily in your Razor Views you can inherit from the generic ConcreteViewPage, passing in a Type that was created by Concrete.

    @inherits ConcreteContentTypes.Core.ViewTemplates.ConcreteViewPage<BlogPostRepository>

This will then give you a strongly typed Model property of type BlogPostRepository.