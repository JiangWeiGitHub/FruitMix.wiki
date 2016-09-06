Version 1

# Drive Folder Xattr

User list: 

1. must be null or array
2. if array, must contains valid UUIDs

owner:must be single item array, container owner's UUID

readlist: must be userlist
writelist: must be userlist

* driver folder must have xattr, otherwise it is not considered as a drive folder
* it must have owner, otherwise it is not considered as a drive folder
* it must has explicit permission, otherwise the permission is overwritten with { r:[], w:[] }

----

* If a file in a drive does not have an owner, it is considered to be [driveOwner].
* If a file/folder in a drive does not have a readlist, it is considered to be null.
* If a file/folder in a drive does not have a writelist, it is considered to be null.

---

* If a file/folder has implicit permission, the permission should be { r: null, w: null }
* If a file/folder has explicit permission, the permission should be { r: [ 0 to n uuids ], w: [0 to n uuids] }

---

since most drive file is has implicit permission, the proto for drive tree should be 
```
{
  owner: [driveowner],
  writelist: null,
  realist: null,
}
```
---

Drive Root Permission
```
{
  owner: [],
  writelist: [0-n],
  readlist: [0-n]
}
```
---

For library

* root folder must be named with uuid, otherwise it is not considered to be a library folder
* root folder must have one owner, otherwise it is not considered to be a library folder

library is flat
all library file has no special permission.

Then library proto looked like
```
  owner: [librayOwner],
  writelist: null,
  readlist: null
```

All library files has no owner, writelist, readlist field.

and for library root, the permission is
```
  owner: [libraryOwner],
  writelist: [] // must be so, read only
  readlist: [] // can be shared, but not be null
```
