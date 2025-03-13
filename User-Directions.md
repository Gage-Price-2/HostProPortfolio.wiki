This is a guide with steps on how to install the application and what prep work needs to be done to run the application. 

### System: 
Only available on Windows OS. recommended Windows 10 or later.

### Installation:
To install you may have two options. Options one is to execute the launcher, if available, and this will install the application onto your machine. Option two is to extract all code files from the Git repository and run the project from Visual Studio. Either way, the project must be opened with Admin privileges. 

### Prepare Hosts File
If there is content in your current Hosts file, it is recommended to make a copy and then to delete everything from the file. The application is trained to understand a certain text format, which might be incompatible with your current file state. If you would rather manually fix the format of your file, please reference the Design Document: "Example Hosts file Format" and follow the rules displayed there. 

### Using the Application
The application will automatically load in the file contents of your hosts file when launched. You can manipulate the comments and IP entries all form the same main page. To delete any entries, press the "X" to the right of the entry. To add an entry, right click on the add button on the top of the page. This will display a dropdown with options for IP Entry or Comment Entry. Now left click on the one you with to add and fill out the fields accordingly. the "Routes To" is the actual DNS name for the IP Address and will auto populate the Ip address when you click out of the box. The "DNS" is the new alias for that the Ip address. Comments can be anything; they are recommended to keep track of the date you created/modified an entry. The whole page will always be editable, and will only save your changes if you click the "Save" button on the top of the page. 