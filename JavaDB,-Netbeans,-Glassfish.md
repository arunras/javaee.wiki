# Java DB
### Registering the Database in NetBeans IDE
1. In the Services window, right-click the Java DB Database node and choose `Properties` to open the Java DB Settings dialog box.
2. For the `Java DB Installation` text field, enter the path to the Java DB root directory (javadb) that you specified in the previous step.
3. For Database Location, use the default location if a location is already provided.
`/usr/local/opt/derby/bin/arundb` then click OK.

### Starting the Server and Creating a Database
1. In the Services window, right-click the `Java DB` node and choose Start Server.
2. Right-click the Java DB node and choose `Create Database` to open the Create Java DB Database dialog.
3. Type `BoxDB` for the Database Name.
4. Type `root` for the User Name and Password. Click OK.