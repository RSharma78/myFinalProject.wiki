When I was executing my project there was an error related with JDK and JRE , it is resolved by the adding JDK run time environment.

Steps are given:


1. Add and set the JRE in Window->Preferences...->Java->Installed JREs:
 

solution 2


2. For me an extra step was needed: going to the properties of said project->java build path->libraries->select "JRE System Library", click Edit and select "Workspace default JRE