	public static void postStatus(String msg, Facebook fb) {
		try 
		{
			fb.postStatusMessage(msg);
		} 
		catch (FacebookException e) 
		{
			logger.error(e);
		}		
	}