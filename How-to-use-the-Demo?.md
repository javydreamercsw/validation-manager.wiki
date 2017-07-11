Validation Manager is released as a demo package. Follow this steps in order to use the demo.

1. Download the release war file from [here](https://github.com/javydreamercsw/validation-manager/releases). **Note:** Keep in mind that released marked as Pre-Release might have bugs and are to be considered work in progress. Although I make the best I can to make sure the database can be upgraded across versions as new features are added the database is in constant change. That said, it is not suggested to be used in production environment until it is released to a major revision (i.e. x.0.0).
1. Download appropriate Tomcat Server from [here](https://tomcat.apache.org/). Validation Manager has been developed and tested on Tomcat 8 but should work in any later versions. Just follow the applicable instructions for the version you are using instead of the ones listed in this guide.
1. Install Tomcat as per the applicable instructions found [here](https://tomcat.apache.org/tomcat-8.0-doc/setup.html).
1. Start the Tomcat Server.
1. Place the downloaded war file in $CATALINA_BASE/webapps/. Where $CATALINA_BASE is the installation folder of Tomcat.
1. Open your browser and go to [http://localhost:8080/validation-manager](http://localhost:8080/validation-manager). Change the port (i.e. 8080) to the appropriate port if Tomcat was configured to run on a different port during installation.
1. From here you can follow the [Tutorial](Tutorial) to explore Validation Manager.