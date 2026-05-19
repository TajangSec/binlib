USAGE:

```bash
LD_PRELOAD=./libcrypto.so.1.0.0 ./md5calculator
```

or：

```bash
LD_LIBRARY_PATH=. ./md5calculator
```



filelist:

```text
binlib
├── 32
│   ├── ld-2.23.so
│   ├── libc-2.23.so
│   └── libcrypto.so.1.0.0
├── 64
│   ├── ld-2.23.so
│   ├── libc-2.23.so
│   └── libcrypto.so.1.0.0
```

