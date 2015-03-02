**Project Description**
The project presents .NET 4.0 library NFile (different file/folder implementations).


The project presents .NET 4.0 library NFile.
The library implements several types of "File" and "Folder" classes:
* **TemporaryFile** implements temporary file. The file always will be deleted (in Dispose() or in ~TemporaryFile() finalizer methods).
* **TemporaryFolder** implements temporary folder. The folder always will be deleted (in Dispose() or in ~TemporaryFolder() finalizer methods).


To install NFile, run the following command in the [Package Manager Console](http://docs.nuget.org/docs/start-here/using-the-package-manager-console)

### **`PM> Install-Package NFile.Framework`**