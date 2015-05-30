All Concrete models are aware of how to persist changes to them and are capable of creating and deleting the content they represent.

### Creating and Updating
There are 2 methods provided for saving content:

	public void Save(int userId = 0, bool raiseEvents = true)

	public Attempt<Umbraco.Core.Publishing.PublishStatus> SaveAndPublishWithStatus(int userId = 0, bool raiseEvents = true)

These basically just call the associated methods on the Umbraco [Content service](https://our.umbraco.org/documentation/Reference/Management-v6/Services/ContentService). 

If the object you call these on represents an existing content item then that content item will be updated. If the object is a new object you have created then these methods will create the content item in the database for you. 

_In order for creation to work you must have set at least the Name and ParentId properties. If you haven't an InvalidOperationException will be thrown._

### Deleting
All models have a Delete method which calls the Delete method on the Umbraco Content serivce:

	public void Delete(int userId = 0)

### Creation Example
In the sandbox project in the repository I have created an example of using Concrete to create Blog Comments. 

**BlogPost.cshtml**   
The BlogPost view includes a partial view containing a form for creating comments:

	@Html.Partial("BlogSubmitComment", new BlogComment() { ParentId = Model.Id })

Here we pass in a model of a new BlogComment, setting the ParentId property of the blog post we are on. 

**BlogSubmitComment.cshtml**   
On the partial view for the form we specify the model as BlogComment. 

I am using an Ajax form (not very well!) to submit the comments to a WebApi controller. We can use the HtmlHelper methods to create our form fields as the model is set a BlogComment. The Mvc unobtrusive validation is enabled in the project so the \[Required\] attributes added to the properties of the BlogComment class by Concrete mean that no additional work to get basic validation on the form is needed. See more about this [here](https://github.com/DaveGreasley/ConcreteContentTypes/wiki/Model-Validation-and-Meta-Data). 
 
	@model BlogComment

	<script type="text/javascript">

		function CommentSubmitSuccess() {
			$("#commentSubmitForm").hide();
			$("#commentSuccess").show();
		}
	</script>

	<div id="commentSubmitForm">
		@using (Ajax.BeginForm(new AjaxOptions() 
			{ 
				Url = "/umbraco/api/BlogCommentApi/SubmitBlogComment",
				HttpMethod = "Post", 
				OnSuccess = "CommentSubmitSuccess"
			}))
		{
			@Html.HiddenFor(x => x.ParentId)
	 
			<label>Your Name</label>
			@Html.TextBoxFor(x => x.FullName)
			@Html.ValidationMessageFor(x => x.FullName)
			<br /><br />
			<label>Comment</label>
			@Html.TextAreaFor(x => x.Comment);
			@Html.ValidationMessageFor(x => x.Comment)
			<br /><br />
		
			<input type="submit" value="Submit" />
		}
	</div>
	<div id="commentSuccess" style="display:none">
		Thanks for your comment!
	</div>

**BlogCommentApiController.cs**   
This is the WebApi controller that handles the post from the form. The SubmitBlogComment method handles the post:

		[HttpPost]
		public bool SubmitBlogComment(BlogComment comment)
		{
			comment.Name = "Comment " + DateTime.Now.ToString();

			var result = comment.SaveAndPublishWithStatus();

			return result.Success;
		}

This method has been made very simple by Concrete. It takes a BlogComment object as an input parameter. The ParentId was set previously in the BlogPost view and the content was set by the user on the form so all we have to do is set the Name and then call SaveAndPublishWithStatus method on the BlogComment. We then simply return the result of the creation to the Client. 