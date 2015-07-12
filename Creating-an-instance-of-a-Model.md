Concrete models have 5 constructors:

    Model()

A blank constructor that allows you to use the models without the need for an IPublishedContent object. This will primarily be used for serialization but can be used for the creation of content.

    Model(string name, int parentId)

A constructor that takes a Name and Parent Id. This is used for creation of content.

    Model(string name, IConcreteModel parent)

A constructor that takes a Name and another Concrete Model as its parent. This is used for the creation of content.

    Model(int contentId)

A constructor that takes an integer Id of a content item. This will find the IPublishedContent item from the published cache and populate the model with the corresponding values. 

    Model(IPublishedContent content)

A constructor that takes an IPublishedContent object. The passed object will be used to populate the Model.