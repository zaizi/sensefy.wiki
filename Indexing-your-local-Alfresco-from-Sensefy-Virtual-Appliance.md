#A common Use Case
It's likely you want to index an Alfresco instance based on the following parameters:    
* You have Alfresco in your laptop (localhost)    
* You just downloaded Sensefy as a Vagrant image and want to index that Alfresco
    
Follow the next guide to understand how this can be achieved by adding two simple additional steps.    

#Step by Step guide    
##Install Sensefy Vagrant Box    
Install Sensefy Vagrant Box as described [here](https://github.com/zaizi/sensefy/wiki/Setting-up-your-Sensefy-Virtual-Appliance#install-sensefy-vagrant-box)    

##Enable public network configuration in your Vagrant file    
Open your Vagrant file created after you setup Sensefy VM for being edited
1. Vagrantfile should be located at the same level where the file Sensefy-1.2.box was deployed    
vi Vagrantfile        
2. Uncomment public network parameter to enable it. Save it.    
    
`config.vm.network "public_network"`    
3.  Restart Vagrant VM 
vagrant reload   

##Change alfresco.host and share.host properties from localhost to local ip

Obtain your local ip by running ifconfig or any equivalent command in your OS.     
Edit your alfresco-global.properties to specify your ip in them:    
Note $ALFRESCO_BASE_DIR is the path to your Alfresco main folder    
vi $ALFRESCO_BASE_DIR/tomcat/shared/classes/alfresco-global.properties    
 
* Edit this value:    
`#alfresco.host=localhost`    
`alfresco.host=192.168.0.100 # This is a local ip example`    
 
* Double check you have the next attribute in your alfresco-global.properties:
    
`alfresco.port=8080`     
    
_Note this value is normally set to 8080 unless it's intentionally changed. If that value is not present in your alfresco-global.properties please add it as well._    
   

* Apply Sensefy AMPs as described [here](https://github.com/zaizi/sensefy/wiki/Setting-up-your-Sensefy-Virtual-Appliance#install-alfresco-amp)    
* Restart alfresco    
This is a command you may execute from the OS where you have installed Alfresco.    
AN example on a Linux workstation is:    
 
sh $ALFRESCO_BASE_DIR/alfresco.sh restart    