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
gprof -q -b -l -c -z curl > gprof.out.txt
```

### Additional Info

#### Diff for ./tests/testcurl.pl

With these changes, the build folder created by the test suite wont be deleted when the tests are done. In this build folder, the executable for curl can be found in: `./build-{####}/src/.libs/`

```diff
git diff tests/testcurl.pl
diff --git a/tests/testcurl.pl b/tests/testcurl.pl
index 8c804e4..5819b19 100755
--- a/tests/testcurl.pl
+++ b/tests/testcurl.pl
@@ -231,12 +231,12 @@ sub mydie($){
     if ($pwd && $build) {
       # we have a build directory name, remove the dir
       logit "removing the $build dir";
-      rmtree "$pwd/$build";
+      # rmtree "$pwd/$build";
     }
     if (-r $buildlog) {
       # we have a build log output file left, remove it
       logit "removing the $buildlogname file";
-      unlink "$buildlog";
+      # unlink "$buildlog";
     }
     logit "ENDING HERE"; # last line logged!
     exit 1;
```
#### To run testcurl.pl after previous changes done

This will run the test suite and generate a gmon.out file in: `./build-{####}/`

```sh
./tests/testcurl.pl --configure="CFLAGS=-pg LDFLAGS=-pg" --nogitpull --nocvsup
```

This will run the test suite including unit tests. Running the tests in this configuration will allow the generation of a bigger call graph.

```sh
./tests/testcurl.pl --configure="CFLAGS=-pg LDFLAGS=-pg --debug-enabled" --nogitpull --nocvsup
```

Specific individual tests can be run by providing the test id to the testcurl.pl script. Like this:
```sh
./tests/testcurl.pl --configure="CFLAGS=-pg LDFLAGS=-pg --" --runtestopts="TEST_ID" --nogitpull --nocvsup
```


#### Obtain the callgraph

1. `cd` to `./build-####/`
2. Run: `gprof -q -b -l -c -z ./src/.libs/curl > gprof.out.txt`

The call graph obtained using this method doesn't seem complete.