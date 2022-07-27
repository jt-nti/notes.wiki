

```shell
go test -v -count=1 -timeout=30m ./integration/pvtdata/...
ginkgo --focus "Pvtdata purge" ./integration/pvtdata
```
