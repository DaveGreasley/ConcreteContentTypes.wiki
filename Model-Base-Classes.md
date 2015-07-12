Models generated for Content Types will all inherit from a partial class called UmbracoContent. This will be generated along with Model classes and allows you to add properties / functionality to all Content Type model classes in one place.

Models generated for Media Types will all inherit from a partial class called UmbracoMedia. Again, this will be generated along with Model classes.


Both of these classes inherit the IConcreteModel interface. This is an interface specified in the Concrete core that provides basic properties and methods available to all Concrete models.