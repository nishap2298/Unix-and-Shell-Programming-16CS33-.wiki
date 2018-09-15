### Command name: mknod  

***

### Command Description:  
* Create the special file NAME of the given TYPE.

* The system call mknod() creates a filesystem node (file, device special file or named pipe) named pathname, with attributes specified by mode and dev.
* The mode argument specifies both the permissions to use and the type of node to be created. It should be a combination (using bitwise OR) of one of the file types listed below and the permissions for the new node.

* The permissions are modified by the process’s umask in the usual way: the permissions of the created node are (mode & ~umask).

* The file type must be one of S_IFREG, S_IFCHR, S_IFBLK, S_IFIFO or S_IFSOCK to specify a normal file (which will be created empty), character special file, block special file, FIFO (named pipe), or Unix domain socket, respectively. (Zero file type is equivalent to type S_IFREG.)

* If the file type is S_IFCHR or S_IFBLK then dev specifies the major and minor numbers of the newly created device special file; otherwise it is ignored.

* If pathname already exists, or is a symbolic link, this call fails with an EEXIST error.

* The newly created node will be owned by the effective user ID of the process. If the directory containing the node has the set-group-ID bit set, or if the filesystem is mounted with BSD group semantics, the new node will inherit the group ownership from its parent directory; otherwise it will be owned by the effective group ID of the process.

***

### Command Options:  
-m, --mode=MODE  
* Set file permission bits to MODE, not a=rw - umask  

-Z  
* Set the SELinux security context to default type

***
**Output:**

![](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcSX7FxhZAtTx79UX_hOqON8jm5IlawWPlzLqHpg2qs9o08Cwqq4HQ)
  

