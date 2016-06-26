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










      