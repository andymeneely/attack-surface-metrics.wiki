## How to generate cURL call graph

### Obtaining the source code

```sh
git clone https://github.com/bagder/curl.git
```

### Compiling

```sh
./buildconf
./configure CFLAGS=-pg LDFLAGS=-pg
make
```

The compiled binary is located here:
```sh
/curl/src
```

### Generating call graph with cflow
```sh
cflow -b -r `find -name "*.c"`
```
