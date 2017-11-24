`
	public static void printPost(Post posts_) 
	{
		if(posts_.getStory() != null)
		{
			System.out.println("Story: " + posts_.getStory());
		}
		if(posts_.getMessage() != null)
		{
			System.out.println("Mensaje: " + posts_.getMessage());
		}
		System.out.println(". . . . . . . . . . . . . . . . . .");
	}
`