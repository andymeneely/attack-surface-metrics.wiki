# How to generate Android call graphs

## Prerequisites

### JDK (Using open jdk)

```sh
sudo apt-get install openjdk-7-jdk
```

### dex2jar

```
https://code.google.com/p/dex2jar/
```

Just download and extract.

### java-callgraph

```
https://github.com/gousiosg/java-callgraph
```

Clone and install. Note that maven is needed to build the java-callgraph.

```
git clone git@github.com:gousiosg/java-callgraph.git
cd java-callgraph
mvn install
```

Executables will be created in `./target/`.

`javacg-0.1-SNAPSHOT-static.jar` is the one we use.

## Generating the call graph

### 1. Obtain the APK

```
http://apps.evozi.com/apk-downloader/
```

### 2. Create the dex file from the APK

```sh
jar xvf input/[APK FILE] classes.dex
```

### 3. Move the classes.dex file to its own folder

```sh
mv classes.dex output
```

### 4. Create the jar from dex file

```sh
dex2jar-0.0.9.15/dex2jar.sh output/classes.dex
```

### 5. Obtain call graph from jar

```sh
java -jar javacg-0.1-SNAPSHOT-static.jar output/classes_dex2jar.jar
```