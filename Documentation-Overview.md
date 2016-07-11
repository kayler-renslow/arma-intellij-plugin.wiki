### Wiki documentation
All commands and BIS functions have the wiki documentation stored inside the plugin. To access the wiki documentation for commands and BIS functions, press ctrl+Q on the command/BIS function. Since the documentation is stored internally, you have access to the documentation without ever needing an internet connection or an opened browser window. Some links inside the documentation window can link to other documentation. For instance, you can link from createVehicle documentation to getPos documentation without needing to reopen a new window.

### Documentation tags
Function documentation has always supported HTML support. However, there wasn't functionality to link to a command  or BIS function documentation saved within the plugin. Documentation tags allow just that. When the tags are used in the comment, they will automatically be converted into an internal link in the documentation viewer.

Example use cases:
````
/*
See @command createVehicle to learn how to create vehicles
See @bis BIS_fnc_mp to send something to server.
See @fnc myTag_fnc_myDescriptionExtFunction to learn something.
*/
````
### Finding usages of Stringtable.xml entries and Refactor-Renaming Them
Any stringtable key used with localize will now have a reference to stringtable.xml. Intellij will highlight the stringtable key to show that it references something. You can right click the highlighted area and refactor-rename it to change the stringtable.xml entry. This will also work the other way around (e.g.: ID="str_myTag_Yes" and right click the text in quotes)
````
localize "str_myTag_Yes" //will highlight str_myTag_Yes if tag exists in stringtable.xml
````
