All model classes are declared as Partial and as such allow you to add to them without editing the automatically created files. 

	public partial class BlogComment : UmbracoContent
	{
	}

*Note: Do not edit the generated files themselves! Any changes will be overwritten next time the models are regenerated.*

Additional attributes can be added to the existing properties on the generated classes by creating a meta data class like so:

	[MetadataType(typeof(BlogCommentMetaData))]
	public partial class BlogComment
	{
	}

	public class BlogCommentMetaData
	{
		[Phone]
		public string FullName { get; set; }

		[EmailAddress]
		public string Comment { get; set; } 
	}

You need to create a partial class and add a MetadataType attribute, from the System.ComponentModel.DataAnnotations namespace, to it with a type property pointing to a meta data class.

You need to specify the properties in the meta data class with the same access modifier (Public), type (string) and name (FullName) as the existing property. You can then add additional attributes in the properties in the meta data class and these will be applied to original model class. 

You can also add new properties and methods to the partial class and these will be available wherever you use the model class. The partial class needs to be in the same project and namespace as the original class. 

There is a working example of the above code in the sandbox site in the repository.