If a property has been defined as Required then we add a [Required] attribute to the property in our model class. This means if we use our model classes for forms then we automatically have required field validation. 

Also if you have specified a Description against a property to help content editors understand its purpose this description will be brought through as as a summary against the property on the class:

		/// <summary>
		/// The full name of the person submitting the comment
		/// </summary>
		[Required]
		public string FullName { get; set; } 	
