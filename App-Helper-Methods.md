[[Helper Methods|Helper-Methods]]
## App Methods

### copyFileToHostWeb
Copies a file from the app web to the host web. The file will automatically be checked-out, checked-in and published.
#### Input Parameters
* fileUrl: string - The relative url of the source file to the app web.
* dstFolder: string | Types.IFolder - The relative url of the destination folder to the host web, or destination folder.
* overwriteFl?: Boolean - Flag to overwrite the file if it exists.
* rootWebFl?: Boolean - Flag to target the root web of the site collection, the host web otherwise.

### copyFilesToHostWeb
Copies files from an app web to the host web. The files will automatically be checked-out, checked-in and published.
#### Input Parameters
* fileUrls: Array<string> - The relative urls of the source files to the app web.
* dstFolders: Array<string> - The relative urls of the destination folders to the host web.
* overwriteFl?: Boolean - Flag to overwrite the file if it exists.
* rootWebFl?: Boolean - Flag to target the root web of the site collection, the host web otherwise.

### createSubFolders
Creates sub-folders.
#### Input Parameters
* folder: Types.IFolder - The folder to create the sub-folders in.
* subFolderUrl: string - The relative url of the sub-folder to create.

### getFolder
Gets the folder, and optionally creates it if it doesn't exist.
#### Input Parameters
* web: $REST.Types.IWeb - The web to creation the folder in.
* folderUrl: string - The relative url of the destination folder to the web.
* createFl?: Boolean - Flag to create the sub-folder(s) if it doesn't exist.

### removeEmptyFolders
Removes empty folders.
#### Input Parameters
* web: $REST.Types.IWeb - The web to creation the folder in.
* folderUrls: Array<string> - The relative urls of the destination folders to the web.

### removeFile
Remove a file from a web.
#### Input Parameters
* web: $REST.Types.IWeb - The web to creation the folder in.
* fileUrl: string - The relative url of the file to the web.

### removeFiles
Removes files from a web.
#### Input Parameters
* web: $REST.Types.IWeb - The web to creation the folder in.
* fileUrls: string - The relative urls of the files to the web.