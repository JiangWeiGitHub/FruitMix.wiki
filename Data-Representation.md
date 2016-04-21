### Overview
There is a very important date structure which called "node" in this project, and each node represents a file (or folder). So the whole filesystem is just a tree which made up of a lot of nodes.<p>
PS: In this project, we use "object" to describe this data structure.<p>

### Description
* Node<p>
There has many attributes below:<p>

                _uuid: uuid (string)
                _type: file or folder (string)
                _parent: parent node or null (string)
                _children: array of nodes or null (node object)
                
                _path: internal attribute, filesystem's path of the file corresponding to this node (ignore)
                
                _readlist: uuids of users who can read this node (string)
                _writelist: uuids of users who can write this node (string)
                _resharelist: uuids of users who can share this node (string)
                _owner: uuid of owner for this node (string)
                
                _changetime: ctime (ignore)
                _accesstime: atime (ignore)
                _modifytime: mtime (string)
                
                _size: internal attribute, size of the file corresponding to this node, folder is always 4096 (ignore)
                
                _hash: hash value (string)