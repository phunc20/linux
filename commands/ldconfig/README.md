```
$ /sbin/ldconfig -p | grep  libstdc++
        libstdc++.so.6 (libc6,x86-64) => /usr/lib/libstdc++.so.6
        libstdc++.so (libc6,x86-64) => /usr/lib/libstdc++.so
$ ldconfig -p | grep  libstdc++
        libstdc++.so.6 (libc6,x86-64) => /usr/lib/libstdc++.so.6
        libstdc++.so (libc6,x86-64) => /usr/lib/libstdc++.so
$ which ldconfig
/usr/bin/ldconfig
```
