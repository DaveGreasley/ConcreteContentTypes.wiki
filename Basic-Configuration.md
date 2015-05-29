Once you have [installed](https://github.com/DaveGreasley/ConcreteContentTypes/wiki/Installation) Concrete you will need to set some basic settings before you can start using it effectively.

In the Config directory of your Umbraco installation you will find a new config file - ConcreteContentTypes.config.

The file has 2 sections, ConcreteContentTypesSettings and ConcreteContentTypeCSharpWriterSettings. We only need focus on the first section to start with. The second section is more advanced and discussed in [Further Configuration](https://github.com/DaveGreasley/ConcreteContentTypes/wiki/Further-Configuration). 

	<ConcreteContentTypesSettings
			Enabled="true"
			GenerateOnContentTypeSave="true"
			CSharpOutputFolder="Models"
			Namespace="ConcreteContentTypes.Sandbox.Models"
			CreateAssembly="false"
			AssemblyName="Concrete.dll"
			AssemblyVersion="1.0.0.0"
			AssemblyOutputFolder="bin" />


* **Enabled:** This property is the on / off switch for Concrete. Set this to disabled in order to stop anything Concrete does from happening.
* **GenerateOnContentTypeSave:** Determines if Concrete should hook into the Save event for Content Types and regenerate models automatically when you save / create them.
* **CSharpOutputFolder:** This is the folder where C# files will be created. This is relative to web site root. You can use "..\..\Somewhere else" as the value for example in order to navigate the folder structure.  
_Note: the user running the web server (IIS / IISExpress) must have write access to this folder._
* **Namespace:** This is the namespace that the generated models will be placed in.

These are the main properties that need setting correctly before use. Everything else can be ignored to start with.

***

The other properties in this section control assembly generation. For some strange reason I decided it would be a good idea if we could compile the generated classes into an assembly as well. I honestly don't know why...

Assembly generation did work when I first wrote it, but has since fallen by the way side as I realised it was pretty useless. I'm not sure if it works, or if anyone would care if did / didn't.
