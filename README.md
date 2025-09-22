Clone the repo.  
Start Docker Desktop - or any other tool applicabel for running containers.  
Navigate to the directory where the repo has been cloned.  
Build the image with the command: ```docker image build --tag=<a_name_of_your_choice:optional_tag_name> .```  
Start a container with ```docker run -p <port_of_your_choice>:3000 <image_name_you_previously_supplied*>```  
Visit ```http://localhost:<port_of_your_choice>```  
*If you do not supply a name, Docker Desktop will provide an sha anyways. You can use it in the place of the name.  
