### Handy `grep` commands for finding environmental variable use:

```
# get each top-level key, by itself, no dupes
grep -rP -ho "environment(\.get\(|\[)(['\"])\K.*?(?=\2)" siteapp/ | sort | uniq
```
```
# show key in original context
grep -rnP -o "environment(\.get\(|\[)(['\"])\K.*?(?=\2)" siteapp/
```