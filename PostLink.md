	public static void postLink(String link, Facebook fb) {
		try 
		{
			fb.postLink(new URL(link));
		} 
		catch (MalformedURLException e) 
		{
			logger.error(e);
		} 
		catch (FacebookException e) 
		{
		logger.error(e);
		}
	}