# Rendering as pdf files
Validation Manager uses OpenOffice to render non-image attachments as pdf for display.

## Setting up OpenOffice

* Download and install the proper installer package from: https://www.openoffice.org/download/

* Start the application as a service. For example on Windows: 
"C:\Program Files (x86)\OpenOffice 4\program\soffice" -headless -nologo -norestore -accept=socket,host=localhost,port=8100;urp;StarOffice.ServiceManager
* Configure the application setting the port and home in the Validation Manager Admin tab.
![Open Office Port](images/screens/ooPort.png)
![Open Office Port](images/screens/ooHome.png)