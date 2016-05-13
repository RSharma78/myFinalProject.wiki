I tried to store the image but it was not in proper place so 


if(dress.getdressid()==0){
		          
	    		model.addAttribute("mprod", dress);
	    	      boolean x=service.addDress(dress);
	    	      
	    	  	String rootPath=request.getSession().getServletContext().getRealPath("/resources/images/"+dress.getdressid()+".jpg");
	    	  	System.out.println("Path = "+rootPath);
	    	  	
	    	  	MultipartFile m=dress.getImg();
	    	  	System.out.println(m.toString());
	    	  	try
	    		{
	    		byte[] bytes = dress.getImg().getBytes();
	    		        BufferedOutputStream stream = new BufferedOutputStream(new FileOutputStream(rootPath));
	    		        stream.write(bytes);
	    		        stream.close();
	    		System.out.println("Image uploaded");
	    		System.out.println("Image is  Inserted");
	    		}
	    		catch(Exception ex)
	    		{
	    		System.out.println(ex.getMessage());
	    		}
	    	      
	    	      ArrayList<Dresses> p= (ArrayList<Dresses>) service.getAllDresses();
	    			Gson gson=new Gson();
	    			String json=gson.toJson(p);
	    	
	    			System.out.println("inserted");;
	    			model.addAttribute("list",json);
	    	      if(x)
	    	        return "adminpage";
	    	      else
	    	    	  return "index";
	    			}
	    			else
	    			{
	           
	        	model.addAttribute("mprod", dress);
	            boolean x=service.updateDress(dress);
	            ArrayList<Dresses> p= (ArrayList<Dresses>) service.getAllDresses();
	      		Gson gson=new Gson();
	      		String json=gson.toJson(p);
	      		System.out.println("ajson: "+json);
	      		model.addAttribute("list",json);
	            if(x)
	              return "adminpage";
	            else
	          	  return "index";
	                }


following code is written