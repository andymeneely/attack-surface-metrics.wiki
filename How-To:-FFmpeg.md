## HOW TO : Generate ffmpeg call graph with gprof

### Initial setup

* Clone ffmpeg from one of its [sources](https://ffmpeg.org/download.html#get-sources).
  
  ```sh
  git clone git://source.ffmpeg.org/ffmpeg.git ffmpeg
  ```

* Get sample files required to run ffmpeg's regression suite, [FATE](https://ffmpeg.org/fate.html).
  
  ```sh
  ./configure
  make fate-rsync SAMPLES=fate-suite/
  ```

### Compile and test

* Configure ffmpeg compilation to generate profiling information.
  
  ```sh
  ./configure --extra-cflags='-pg' --extra-ldflags='-pg'
  ```

* Compile and test.
  
  ```sh
  make fate SAMPLES=fate-suite/
  ```

### Generate call graph

* Generate [flat profile](https://sourceware.org/binutils/docs/gprof/Flat-Profile.html#Flat-Profile) call graph using [gprof](https://sourceware.org/binutils/docs/gprof/).
  
  ```sh
  gprof -q -b -l -c -z ffmpeg_g > gprof_flat_profile.txt
  ```
* Generate call graph using [cflow](http://www.gnu.org/software/cflow/).

  ```sh
  cflow -b -r `find -name '*.c' -or -name '*.h' | grep -vwE '(tests|doc)'` > cflow.txt
  ```