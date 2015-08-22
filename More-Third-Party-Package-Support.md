Concrete supports third party packages that supply their own PropertyValueConverter. Basically if a third party property editor can be used like this:

    @Model.Content.GetPropertyValue<Model>("alias");

then Concrete will be able to create properties for you.

There is one line of configuration needed to tell Concrete that you want it to process a particular property editor. 

Currently I have configured and tested 2 property editors: 

* [Angular Google Maps](https://our.umbraco.org/projects/backoffice-extensions/angulargooglemaps)
* [RJP Multi Url Picker](https://our.umbraco.org/projects/backoffice-extensions/multi-url-picker)

In the ConcreteContentTypes.config file there is a 'ConcreteCSharpWriterSettings' section. The configuration for the above property editors is on lines 33/34:

	<Type alias="RJP.MultiUrlPicker" />
	<Type alias="AngularGoogleMaps" />

All that is needed is to add the PropertyEditorAlias like this and Concrete will start generating properties in the Models for these property editors. 

New Property Editors should be added directly below the above lines and before the next \</SupportedTypes\>. 

[Read more about this section of the configuration file.](https://github.com/DaveGreasley/ConcreteContentTypes/wiki/Configuration)