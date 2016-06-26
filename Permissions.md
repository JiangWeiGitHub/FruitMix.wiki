# Layout

```
/data/fruitmix                        <- special folder
              /drive                  <- special folder
                    /[owner's UUID]   <- drive root
                    /[owner's UUID]
                    ...
              /library                <- special folder
                    /[library's UUID] <- library root
                    /[library's UUID]
```

# Permissions

each folder or files has or has not three lists:

* owner (named as `owner`, only one owner is allowed in current version, may be changed to list in future)
* write list (named as `writelist`)
* read list (named as `readlist`)

```
owner: null, or exactly one user (uuid)
writelist: null or [], with zero or more user uuid as elements
readlist: null or [], with zero or more user uuid as elements
```

# Files or Folders in Drive

A folder in drive is either `root folder` or `non-foot folder`.

For `root folder`, the owner is the `drive owner` and cannot be change.

For `non-root folder or files, (nrff for short)`, the owner may be different, depending on how the files are created, copied, or moved.

In current version, there is no user logic to change owner, so keep this definition to future. If a new file is created, the creator or operator will be the owner.

Any `nrff` must belong to one and only one drive. The only user can change the `writelist` or `readlist`, is the `drive owner`, not the file/folder owner (?) or it's nearest ancestor with an explicit owner.

## Explict and Implicit WR Permission

If a file or folder has `readlist !== null || writelist !== null`, this file/folder has `Explict RW Rermission`. Otherwise (`readlist === null && writelist === null`), it has `Implicit RW Permission`.

~~~~~~~~

Operation:

1. create a new folder in given folder => has the write permission for given folder
2. upload (create) a new file into given folder => has the write permission for given folder
3. rename a target folder or file => has the write permission for the given folder or file
4. read a folder or file => has the read permission for the given folder or file 

~~~~~~~~

If the target has explict permission, rw permission can be directly calculated.

If the target has implicit permission:

1. All drive root is explict, if not, it defaults to `writelist: [], readlist: []`
2. Then an implicit folder/file must have at least one ancestor with explicit rw permission.
3. Walk-up the path towards root, until an explicit node found, and it must be a folder. Using this rw permission to check.














      