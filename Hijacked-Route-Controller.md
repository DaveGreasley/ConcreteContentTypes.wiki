Umbraco allows you to specify a controller that will be used to render certain Content Types. To do this you create an Mvc controller that inherits from the RenderMvcController class in the Umbraco.Web.Mvc namespace:

	public class EverythingController : RenderMvcController
	{
		public ActionResult Index(ConcreteRenderModel<Everything> model)
		{
			return View("Everything", model);
		}
	}

This controller will handle any requests to nodes which have the 'Everything' Content Type, which is picked up from the name of the class 'EverythingController' (ignoring the Controller part, although this is required in order to comply with Mvc convention). 

Here I have created a generic ConcreteRenderModel class which takes a type property of a Concrete model. This can be used as the input parameter on the Index method and will automatically create an instance of your Concrete model. 

In the view you can use the [ConcreteViewPage](https://github.com/DaveGreasley/ConcreteContentTypes/wiki/Razor-Views) as normal:

	@inherits ConcreteContentTypes.Core.ViewTemplates.ConcreteViewPage<Everything>
	@{
		Layout = "";
	}
