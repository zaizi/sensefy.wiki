# Introduction
The following guide is provided to easy the installation and testing of the Sensefy 1.2 bundle.    
It's a full functional VM, packaged to be deployed in  Vagrant.     
 
It's important to note you'll need to install in your alfresco 2 amps provided within the bundle in order to have your Alfresco properly indexed. Read below to understand how this amp installation can be done

# Install Vagrant
Installing Vagrant is quite easy.    
Please follow the guide in the official website :    
https://docs.vagrantup.com/v2/installation/     

# Install Sensefy Vagrant Box
1) Locate a directory to be your Project home, let's call it $PROJECT_HOME    
2) Download the last version of the Sensefy box by running the following commands: 


__cd $PROJECT_HOME    
vagrant box add zaizi/sensefy    		        
vagrant init zaizi/sensefy           	     	
vagrant up__    	     
   

And that's it !
Your Sensefy system will be running in the virtual machine  and accessible by default in your local machine at the following URLs :

__http://localhost:9090/SensefyUI/         
http://localhost:9090/solr        
http://localhost:9090/mcf-crawler-ui__        
 
Note that the running system will be configured with a set of default configurations.  
You may now want to index your repositories according to your use case:
* [Index Single Alfresco](https://github.com/zaizi/sensefy/wiki/Setting-up-your-Sensefy-Virtual-Appliance#index-single-alfresco)
* [Index Windows Share](https://github.com/zaizi/sensefy/wiki/Setting-up-your-Sensefy-Virtual-Appliance#index-windows-shares)
* [Index Multiple Alfresco instances](https://github.com/zaizi/sensefy/wiki/Setting-up-your-Sensefy-Virtual-Appliance#install-multi-alfresco-instances)
* [Index Multiple Alfrescos + Windows Share](https://github.com/zaizi/sensefy/wiki/Setting-up-your-Sensefy-Virtual-Appliance#index-singlemulti-alfresco--windows-shares)
    

Follow those instructions but don't forget to install Sensefy AMPs in those Alfresco you want to index!    

***
     
#Install Alfresco Amp
Install AMPs file    
Copy the content of amps folder from Sensefy vagrant box (/opt/sensefy-1,2/amps) into Alfresco/amps, where Alfresco it's the path to your Alfresco installation server (e.g. /opt/alfresco-4.2)    
Execute the following command:    
 
__cd AlfrescoHome    
sh bin/apply_amps.sh__    
 
Note: In case your Alfresco installation does not provide such script, go [here](http://docs.alfresco.com/4.1/tasks/amp-install.html) to understand how to install some AMPs file in your Alfresco    

You may want to index some local Alfresco (i.e. from your localhost machine) to Sensefy Virtual appliance. [Here](https://github.com/zaizi/sensefy/wiki/Indexing-your-local-Alfresco-from-Sensefy-Virtual-Appliance) you can find a tutorial on how to get this done

***

# Index Single Alfresco
To index your Alfresco instance we need to access the vagrant VM, configure your properties and run the update configuration script. Then just simply need to wait and the magic is done , your content will be indexed within minutes    



Log in the virtual appliance terminal by running:    
    
__vagrant ssh__      
       
    
Once inside, run the following commands:    
    
__cd  /opt/sensefy-1.2/configuration    
sudo vi sensefy.properties    
cd /opt/sensefy-1.2/bin/config    
sudo sh updateSensefyConfig.sh__    

Edit sensefy.properties as follows:    
### Sensefy Indexer Properties File    (Alfresco configurations)    
    
sensefy.alfresco.server=&lt;your Alfresco host URL&gt;    
sensefy.alfresco.port=&lt;your Alfresco port&gt;    
sensefy.alfresco.path=&lt;your Alfresco application path&gt;    
sensefy.alfresco.user=&lt;your Alfresco user&gt;    
sensefy.alfresco.password=&lt;your Alfresco password&gt;    


In case you want to configure LDAP authentication and authorization, configure Sensefy API AD properties in the same file:    
 
### LDAP/AD configuration    
ldap.server=ldap://localhost:33389              \# _Endpoint for the LDAP/Active Directory server_    
ldap.user.search.filter=(uid={0})               \# _Filter used to search the users for authentication.                                                                             {0} will be replaced with the username provided at login_    
ldap.user.search.base=ou=people                 \# _Base DN used to looking for people. User filter will be applied over this DN_    
ldap.group.search.filter=(uniquemember={0})     \# _Filter used to looking for the groups containing the user roles (permissions). {0} will be replaced by the username provided at login_    
ldap.group.search.base=ou=group                 \# _Base DN used to looking for groups containing the user roles (permissions). Group filter will be applied over this DN_    
ldap.group.role.attribute=cn                    \# _The group attribute containing the roles of the user_         

Note: Search endpoints in Sensefy Search API use permission rules to allow certain user performs requests to it. Right now only admin and user roles are allowed to access the search endpoint so the ldap.group.role.attribute content in LDAP/AD should contain either admin or user.    

***

#Index Windows Shares 
This configuration offered by the basic Sensefy bundle is to index content from Windows Shares file system.
Then we simply need to wait and the magic is done 
 
Log in the virtual appliance terminal by running:    
    
__vagrant ssh__      
       
    
Once inside, run the following commands:    
    

__cd  /opt/sensefy-1.2/configuration    
sudo vi sensefy.properties    
cd /opt/sensefy-1.2/bin/config    
sudo sh updateSensefyConfig.sh__    

Edit sensefy.properties as follows:    

### Sensefy Indexer Properties File    

**Windows Shares configuration**        
sensefy.shares.server=&lt;your Windows Shares host URL&gt;         
sensefy.shares.domain=&lt;your Windows Shares authentication domain&gt;        
sensefy.shares.user=&lt;your Windows Shares administrator user&gt;        
sensefy.shares.password=&lt;your Windows Shares administrator password&gt;        

You may need to configure your AD in order to reach Share Folder with permissions. Do it as follows:
 
### LDAP/AD configuration
ldap.server=ldap://localhost:33389              \# _Endpoint for the LDAP/Active Directory server_    
ldap.user.search.filter=(uid={0})               \# _Filter used to search the users for authentication.                                                                             {0} will be replaced with the username provided at login_    
ldap.user.search.base=ou=people                 \# _Base DN used to looking for people. User filter will be applied over this DN_    
ldap.group.search.filter=(uniquemember={0})     \# _Filter used to looking for the groups containing the user roles (permissions). {0} will be replaced by the username provided at login_    
ldap.group.search.base=ou=group                 \# _Base DN used to looking for groups containing the user roles (permissions). Group filter will be applied over this DN_    
ldap.group.role.attribute=cn                    \# _The group attribute containing the roles of the user_     

Note: Search endpoints in Sensefy Search API use permission rules to allow certain user performs requests to it. Right now only admin and user roles are allowed to access the search endpoint so the ldap.group.role.attribute content in LDAP/AD should contain either admin or user.

***

#Install Multi Alfresco Instances

Sensefy so far supports out of the box 2 Alfresco instances. To configure this it's not so much different from the single instance configuration :    
Then we simply need to wait and the magic is done    

Log in the virtual appliance terminal by running:    
    
__vagrant ssh__      
       
    
Once inside, run the following commands:    
    
   
__sudo cd  /opt/sensefy-1.2/configuration    
sudo vi sensefy.properties     
cd /opt/sensefy-1.2/bin/config    
sudo sh updateSensefyConfig.sh__    
 
Edit sensefy.properties as follows:    
 
### Sensefy Indexer Properties File    
**Alfresco configurations**    
sensefy.alfresco.server=&lt;your Alfresco host URL&gt;    
sensefy.alfresco.port=&lt;your Alfresco port&gt;    
sensefy.alfresco.path=&lt;your Alfresco application path&gt;    
sensefy.alfresco.user=&lt;your Alfresco user&gt;    
sensefy.alfresco.password=&lt;your Alfresco password&gt;     
       
**Alfresco 2 configurations**     
sensefy.alfresco2.server=&lt;your Alfresco host URL&gt;    
sensefy.alfresco2.port=&lt;your Alfresco port&gt;    
sensefy.alfresco2.path=&lt;your Alfresco application path&gt;    
sensefy.alfresco2.user=&lt;your Alfresco user&gt;    
sensefy.alfresco2.password=&lt;your Alfresco password&gt;   
 
In case you want to configure LDAP authentication and authorization, configure Sensefy API AD properties in the same file:    

### LDAP/AD configuration
ldap.server=ldap://localhost:33389              \# _Endpoint for the LDAP/Active Directory server_    
ldap.user.search.filter=(uid={0})               \# _Filter used to search the users for authentication.                                                                             {0} will be replaced with the username provided at login_    
ldap.user.search.base=ou=people                 \# _Base DN used to looking for people. User filter will be applied over this DN_    
ldap.group.search.filter=(uniquemember={0})     \# _Filter used to looking for the groups containing the user roles (permissions). {0} will be replaced by the username provided at login_    
ldap.group.search.base=ou=group                 \# _Base DN used to looking for groups containing the user roles (permissions). Group filter will be applied over this DN_    
ldap.group.role.attribute=cn                    \# _The group attribute containing the roles of the user_     

Note: Search endpoints in Sensefy Search API use permission rules to allow certain user performs requests to it. Right now only admin and user roles are allowed to access the search endpoint so the ldap.group.role.attribute content in LDAP/AD should contain either admin or user.


***

#Index Single/Multi Alfresco + Windows Shares 
The final configuration offered by the basic Sensefy bundle is to index content both from Alfresco instances and a Windows Shares file system:
Then we simply need to wait and the magic is done 
 
Log in the virtual appliance terminal by running:    
    
__vagrant ssh__      
       
    
Once inside, run the following commands:    
    

__cd  /opt/sensefy-1.2/configuration    
sudo vi sensefy.properties    
cd /opt/sensefy-1.2/bin/config    
sudo sh updateSensefyConfig.sh__    

Edit sensefy.properties as follows:    

### Sensefy Indexer Properties File    
**Alfresco 1 configurations**        
sensefy.alfresco.server=&lt;your Alfresco host URL&gt;    
sensefy.alfresco.port=&lt;your Alfresco port&gt;    
sensefy.alfresco.path=&lt;your Alfresco application path&gt;    
sensefy.alfresco.user=&lt;your Alfresco user&gt;    
sensefy.alfresco.password=&lt;your Alfresco password&gt;    

    	
**Alfresco 2 configurations**      
    	   
sensefy.alfresco2.server=&lt;your Alfresco host URL&gt;    
sensefy.alfresco2.port=&lt;your Alfresco port&gt;    
sensefy.alfresco2.path=&lt;your Alfresco application path&gt;    
sensefy.alfresco2.user=&lt;your Alfresco user&gt;    
sensefy.alfresco2.password=&lt;your Alfresco password&gt;    

**Windows Shares configuration**        
sensefy.shares.server=&lt;your Windows Shares host URL&gt;         
sensefy.shares.domain=&lt;your Windows Shares authentication domain&gt;        
sensefy.shares.user=&lt;your Windows Shares administrator user&gt;        
sensefy.shares.password=&lt;your Windows Shares administrator password&gt;        

You may need to configure your AD in order to reach Share Folder with permissions. Do it as follows:
 
### LDAP/AD configuration
ldap.server=ldap://localhost:33389              \# _Endpoint for the LDAP/Active Directory server_    
ldap.user.search.filter=(uid={0})               \# _Filter used to search the users for authentication.                                                                             {0} will be replaced with the username provided at login_    
ldap.user.search.base=ou=people                 \# _Base DN used to looking for people. User filter will be applied over this DN_    
ldap.group.search.filter=(uniquemember={0})     \# _Filter used to looking for the groups containing the user roles (permissions). {0} will be replaced by the username provided at login_    
ldap.group.search.base=ou=group                 \# _Base DN used to looking for groups containing the user roles (permissions). Group filter will be applied over this DN_    
ldap.group.role.attribute=cn                    \# _The group attribute containing the roles of the user_     

Note: Search endpoints in Sensefy Search API use permission rules to allow certain user performs requests to it. Right now only admin and user roles are allowed to access the search endpoint so the ldap.group.role.attribute content in LDAP/AD should contain either admin or user.