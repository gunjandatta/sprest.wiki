[[Home|Home]]
## Methods

### copyFileToHostWeb
* srcFileUrl: string
* dstFolder: Types.IFolder
* overwriteFl?: boolean
Copies a file from the app web to the host web.

### copyFileToHostWeb
* srcFileUrl: string
* dstFolderUrl: string
* overwriteFl?: boolean
Copies a file from the app web to the host web.

### copyFilesToHostWeb
* fileUrls: Array<string>
* folderUrls: Array<string>
* overwriteFl?: boolean
Copies files from an app web to the host web.

### createSubFolders
* folder: Types.IFolder
* subFolderUrl: string
Creates sub-folders.

### getFolder
* web: $REST.Types.IWeb
* folderUrl: string
* createFl?: boolean
Gets the file content.

### removeEmptyFolders
* web: $REST.Types.IWeb
* folderUrls: Array<string>
Removes empty folders.

### removeFile
* web: $REST.Types.IWeb
* fileUrl: string
Remove a file from a web.

### removeFiles
* web: $REST.Types.IWeb
* fileUrls: Array<string>
Removes files from a web.
