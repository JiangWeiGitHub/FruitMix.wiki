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

* owner list (named as `owner`, for historical reason)
* write list (named as `writelist`)
* read list (named as `readlist`)

all three lists can be empty or null, ie `[]` or `null`.

If it's `null`, it means such permission is inherited from nearest ancestor who has an explicit permission definition.

If it's `[]`, it means negation, i.e., the given user does NOT have such permission.






      