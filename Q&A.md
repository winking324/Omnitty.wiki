## Cannot run omnitty on linux?

**ERROR Info:** 

```
$ ./omnitty
./omnitty: error while loading shared libraries: liblog4cplus-2.0.so.3: cannot open shared object file: No such file or directory
$ ldd omnitty
Inconsistency detected by ld.so: dl-version.c: 224: _dl_check_map_versions: Assertion `needed != ((void *)0)' failed!
```
**Fix:**

``` sh
sudo apt-get install libcurl3
```
