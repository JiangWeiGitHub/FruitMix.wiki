# Layout

```
/data/fruitmix                        <- special folder
              /drive                  <- special folder
                    /[drive's UUID]   <- drive root
                    /[drive's UUID]
                    ...
              /library                <- special folder
                    /[library's UUID] <- library root
                    /[library's UUID]
```

# Permissions

Each folder or file has three lists, stored as extended attribute in current version, they are

* owner: exactly one user in current version, if found null or undefined, assign drive or library owner to it.
* writelist: null or [], with zero or more user uuid as elements
* readlist: null or [], with zero or more user uuid as elements

## Drive owner and Library owner

In current design, each drive or library has exactly one owner.

## Drive defaults

If drive's readlist is undefined (no xattr at all) or null, it should be changed to `[]`

If drive's writelist is undefined (no xattr at all) or null, it should be changed to `[]`

If drive's owner is undefined, null, or more than one user, it should be changed to `[owner's uuid]`

These should be done in program initialization stage. (Probably in files module)

## If User is Drive Owner

If the user is drive owner, he/she has full permission to all files and folders in this drive, except change file/folder's owner (undefined now, may be defined in future). 

Modification to root folder is limited. 

1. add user to or remove user out of readlist/writelist is permitted, set readlist/writelist to null is forbidden.
2. owner field is not modifiable, in current version.
3. no rename, delete allowed.

## File or Folder Owner

All files or folders always have owner. If a file/folder is found without owner (and probably no xattr at all), the owner should be assigned to drive owner.

When a file is created by a user, whether drive owner or not, the owner is assigned to this user.

When user operating on files in his/her drive, the owner does mean the *ownership*, that is, he/she can do anything to the files/folders.

When user operating on files in other users drive, the owner may best be explained as 'creator'. There won't be any permission logic resolved with this *creatorship*, this will simplify the permission system design.

## Explicit and Implicit RW Permission

If a file or folder has `readlist !== null || writelist !== null`, this file/folder has `Explict RW Permission`. Otherwise, `readlist === null && writelist === null`, it has `Implicit RW Permission`.

For Implicit RW Permission:

1. Drive Root is always Explicit, as explained above.
2. Then an implicit folder/file must have at least one ancestor with explicit rw permission.
3. Walk-up the path towards root, until an explicit node found, and it must be a folder. Using this rw permission to check.

## W, R, `[]` and `null`

`[]` is considered as negation, explicit. `null` is considered as implicit, or inherits.

write permission is defined as the user in the union set of writelist and drive owner.

read permission is defined as the user in the union set of readlist, writelist, and drive owner.

## Operation

1. create a new folder in given folder => has W perm for given folder
2. upload a new file into given folder => has W perm for given folder

3. update a file overwriting a given file => has W perm for given file

4. rename a given folder or file => has the W permission for the given folder or file

5. read a folder or file => has the read permission for the given folder or file 

## For Library File

All library files should have implicit permission. Its permission should be considered as the library root folder's permission, { owner: library owner, writelist: [], readlist, [] }


















      