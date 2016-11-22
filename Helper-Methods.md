[[Home|Home]]
## Methods

### send()
* [[emailCreation|Email-Creation]]

### copyFileToHostWeb(srcFileUrl:string, dstFolder:Types.IFolder, overwriteFl?:boolean): Types.IPromise;
* fileUrl - The source file url, relative to the app web.
* dstFolder - The destination folder.
* overwriteFl - Flag to overwrite the file in the destination folder, if it already exists. This value is falst by default.
Copies a file from the app web to the host web.

### copyFileToHostWeb(srcFileUrl:string, dstFolderUrl:string, overwriteFl?:boolean): Types.IPromise;
* fileUrl - The source file url, relative to the app web.
* dstFolderUrl - The destination folder url, relative to the host web.
* overwriteFl - Flag to overwrite the file in the destination folder, if it already exists. This value is falst by default.
Copies a file from the app web to the host web.

### copyFilesToHostWeb(fileUrls:Array<string>, folderUrls:Array<string>, overwriteFl?:boolean);
* fileUrls - An array of source file urls, relative to the app web.
* folderUrls - An array of destination folder urls, relative to the host web.
Copies files from an app web to the host web

### createSubFolders(folder:Types.IFolder, subFolderUrl:string): Types.IPromise;
* folder - The app web relative url to the source file.
* subFolderUrl - The host web relative url of the destination folder.
Creates sub-folders.

### getFolder(web:$REST.Types.IWeb, folderUrl:string, createFl?:boolean): Types.IPromise;
* web - The web containing the files.
* fileUrls - An array of file urls, relative to the web.
* createFl - Flag to create the folder, if it doesn't exist.
Gets the file content.

### removeEmptyFolders(web:$REST.Types.IWeb, folderUrls:Array<string>): Types.IPromise;
* web - The web containing the files.
* folderUrls - An array of folder urls, relative to the web.
Removes empty folders

### removeFile(web:$REST.Types.IWeb, fileUrl:string): Types.IPromise;
* web - The web containing the files.
* fileUrl - The file url, relative to the web.
Remove a file from a web.

### removeFiles(web:$REST.Types.IWeb, fileUrls:Array<string>): Types.IPromise;
* web - The web containing the files.
* fileUrls - An array of file urls, relative to the web.
Removes files from a web.
