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
/curl/src/.libs/curl
```

### Generating call graph with cflow
```sh
cflow -b -r `find -name "*.c"`
```

### Generating call graph with gprof

1. `cd` to `/curl/src/.libs/curl`
2. Run `curl` so the `gmon.out` file is generated (for a comprehensive call graph, a test suite must be executed here)
3. Run `gprof` with:

```sh
gprof -q -b -l -c -z curl > gprof_flat_profile.txt
```