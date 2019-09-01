### Handy `grep` commands for finding environmental variable use (from [issue #607](https://github.com/GovReady/govready-q/issues/607)):

```
# get each top-level key, by itself, no dupes
grep -rP -ho "environment(\.get\(|\[)(['\"])\K.*?(?=\2)" siteapp/ | sort | uniq
```
```
# show key in original context
grep -rnP -o "environment(\.get\(|\[)(['\"])\K.*?(?=\2)" siteapp/
```

### Slack's notification flow:

<img width="688" alt="screen shot 2017-03-11 at 5 59 46 am" src="https://cloud.githubusercontent.com/assets/24979/23822742/00908340-0621-11e7-8a16-f9e5bde1da42.png">

see: https://twitter.com/mathowie/status/837735473745289218