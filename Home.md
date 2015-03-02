**Project Description**
The project presents .NET 4.0 library NFile (different file/folder implementations).

The project presents .NET 4.0 library NFile.
The library implements several types of "File" and "Folder" classes:
* **TemporaryFile** implements temporary file. The file always will be deleted (in Dispose() or in ~TemporaryFile() finalizer methods).
* **TemporaryFolder** implements temporary folder. The folder always will be deleted (in Dispose() or in ~TemporaryFolder() finalizer methods).

Nuget package can be found: http://nuget.org/packages/NFile.Framework

Also can be installed from nuget:

### **`PM> Install-Package NFile.Framework`**