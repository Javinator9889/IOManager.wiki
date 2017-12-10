One of the best capabilities of this class is that *you can create* and *modify* your files. Also, when you open a file, you can **read** and **write** to a file at the same time.

# Open files

![Open files IOManager](https://github.com/Javinator9889/IOManager/blob/master/pics/openFile.png)

# Create files

![Create file IOManager](https://github.com/Javinator9889/IOManager/blob/master/pics/createFile.png)

# Copy, move and delete files/directories

For this, we have some possible methods:
* `createDir(String dirname)` | `void` - *creates dir and needed directories to be created*
* `deleteDir(String dirname)` | `void` - *deletes directories and their content*
* `deleteFile(String filename)` | `void` - *delete specified file*
* `moveFilesDirs(String originPath, String destinationPath, boolean replaceExisting)` | `void` - *move all files and directories from* `originPath` *to* `destinationPath`.
* `copyFilesDirs(String originPath, String destinationPath, boolean replaceExisting)` | `void` - *copy all files and directories from* `originPath` *to* `destinationPath`*.