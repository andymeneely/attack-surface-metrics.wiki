## How to generate BIND call graph

### Obtaining the source code

```sh
git clone https://source.isc.org/git/bind9.git
```

### Compiling

```sh
./configure CFLAGS=-pg LDFLAGS=-pg
make
```

### Generating call graph with cflow
```sh
cflow -b -r `find -name '*.c' -or -name '*.h'`
```

### Generating call graph with gprof

place holder

### Additional Info

#### Running tests:

Read "Testing" tab in https://www.isc.org/git/bind_developer/

Before building, do:

```sh
cd bin/tests/system
sudo sh ifconfig.sh up
cd ../../..
```

After building, do:

```sh
cd bin/tests/system
sh runall.sh
```