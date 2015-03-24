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

### Using ./tests/testcurl.pl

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
./tests/testcurl.pl --configure="CFLAGS=-pg LDFLAGS=-pg" --runtestopts="TEST_ID" --nogitpull --nocvsup
```


#### Obtain the callgraph

1. `cd` to `./build-####/`
2. Run: `gprof -q -b -l -c -z ./src/.libs/curl > gprof.out.txt`

The call graph obtained using this method doesn't seem complete.

### Using ./tests/runtests.pl

Using runtests.pl to unit test a profiling-enabled version of cURL results in the creation of a gmon.out file for each test case. Generating a sound call graph requires capturing all profile information emitted by cURL when being unit tested. The subsections that follow describe a possible way of achieving this goal.

#### Modify ./tests/runtests.pl

runtests.pl file, among other things, is responsible for executing the test cases in cURL's unit test suite in a sequential fashion. The following patch needs to be applied to ./tests/runtests.pl to preserve the gmon.out file generated at the end of execution of each test case.

```diff
diff --git a/tests/runtests.pl b/tests/runtests.pl
index 1348751..2ca5c29 100755
--- a/tests/runtests.pl
+++ b/tests/runtests.pl
@@ -5172,6 +5172,10 @@ my $count=0;
 
 $start = time();
 
+use File::Path qw(make_path);
+make_path(".gprof");
+use File::Copy;
+
 foreach $testnum (@at) {
 
     $lasttest = $testnum if($testnum > $lasttest);
@@ -5201,6 +5205,9 @@ foreach $testnum (@at) {
         $ok++; # successful test counter
     }
 
+    # move the gmon.out file into its own directory to preserve it
+    move("./gmon.out", "./.gprof/${ok}_gmon.out");
+    
     # loop for next test
 }

```

runtests.pl script now creates a new directory called .gprof in ./tests and moves the gmon.out file generated at the end of execution of each test case into the .gprof directory. The gmon.out file is renamed to %d_gmon.out, where %d is the number of test cases that have succeeded so far.

#### Generating call graph with gprof

The flat profile gprof call graph for each of the gmon.out files may be generated using the following Shell snippet.

```sh
i=1
for file in $(ls ./tests/.gprof/*.out)
do
  `gprof -qblcz ./src/.libs/curl $file > ${i}_gprof.txt`
  ((i++))
done
```
