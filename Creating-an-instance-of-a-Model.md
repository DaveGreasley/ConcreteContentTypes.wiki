Concrete models have 3 constructors:

    Model()

A blank constructor that allows you to use these classes without the need for an IPublishedContent object. This means that they can be deserialized or used as models for the inserting of data.

    Model(int contentId)

A constructor that takes an integer Id of a content item. This will find the IPublishedContent item from the published cache and populate the model with the corresponding values. 

    Model(IPublishedContent content)

A constructor that takes an IPublishedContent object. The passed object will be used to populate the Model.


**Please note: the 2nd and 3rd constructors require valid input. You cannot pass the contentId of or an IPublishedContent object that is a BlogPost to a HomePage model. This will not produce any useful results!**