### Overview
Fruitmix is a kind of service which provides RESTFUL APIs about how to operate filesystem on it, just like creat update read and delete file(s) or folder(s).<p>
It was intended to be fast robust and simple to use.<p>

### Reading Object
* Product Developer<p>
* NAS Enthusiast<p>

### Basic Concept
* ATIME - File Access Time (Is not used in this project)<p>
Access time shows the last time the data from a file was accessed – read by one of the Unix processes directly or through commands and scripts.<p>

* CTIME - File Change Time (Is not used in this project)<p>
ctime also changes when you change file's ownership or access permissions. It will also naturally highlight the last time file had its contents updated.<p>

* MTIME - File Modify Time (Is used in this project)<p>
Last modification time shows time of the  last change to file's contents. It does not change with owner or permission changes, and is therefore used for tracking the actual changes to data of the file itself.<p>

* UUID - Universally unique identifier<p>
This is the only identifier to distinguish different files in this project, it just looks like "123e4567-e89b-12d3-a456-426655440000".

* HASH VALUE<p>
It is a result of a calculation that can be performed on a string of text, electronic file or entire hard drives contents. In this project, we use SHA-256 (hash algorithm), it just looks like "5b218a338592345a6a6d180cbce1a532bb7710bed2e052b1f01425d4514d9534"
