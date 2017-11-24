public static String Save_Post(String fileName, List<Post> posts) 
	{
		File file = new File(fileName + ".txt");
		try 
		{
			if(!file.exists()) 
			{ 
				file.createNewFile(); 
			}
		
		FileOutputStream f = new FileOutputStream(file);
  		
		for (Post p : posts) 
		{
			String m = "";
			if(p.getStory() != null)
			m += "Story: " + p.getStory() + "\n";
			if(p.getMessage() != null)
			m += "Mensaje: " + p.getMessage() + "\n" + ". . . . . . . . . . . . . . . . . . . .\n";
			f.write(m.getBytes());	
		}
			f.close();
			logger.info("Filepath name: '" + file.getName() + "'.");
			System.out.println("Filepath name '" + file.getName() + "'.");
		} 
		
		catch (IOException ex) {logger.error(ex);
	}	
        return file.getName();
  }	
