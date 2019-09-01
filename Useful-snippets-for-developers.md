### Handy `grep` commands for finding environmental variable use (from [issue #607](https://github.com/GovReady/govready-q/issues/607)):

```
# get each top-level key, by itself, no dupes
grep -rP -ho "environment(\.get\(|\[)(['\"])\K.*?(?=\2)" siteapp/ | sort | uniq
```
```
# show key in original context
grep -rnP -o "environment(\.get\(|\[)(['\"])\K.*?(?=\2)" siteapp/
```

