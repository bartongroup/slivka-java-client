This is slivka-java-client - a Java (and SwingJS) library that allows discovery and use of
executable-as-a-service endpoints published with the slivka framework.

For more information see https://wwww.compbio.dundee.ac.uk/slivka and these projects:

- https://github.com/bartongroup/slivka
- https://github.com/bartongroup/slivka-bio

## Building and testing.

Java 27 is required. You probably need a basic gradle install, but since gradlew is used,
all dependencies are downloaded at build time including the toolchain, and right
now a network connection is still required for some tasks.

```
./gradlew test
```

Build and run tests in Java.

```
./gradlew jar
```

Create the java library in ./build/libs

```
./gradlew launchTest
```

Checks the transpiled library can discover services at https://www.compbio.dundee.ac.uk/slivka

```
./gradlew jsLibZip
```

Create a zip of the transpiled classes in slivka-javajs-client/build/swingjs/zip/slivka-client-site.zip 

#### Acknowledgements

Ben Soares developed the SwingJS Gradle plugin whilst developing Jalview 2.12 under GPLv3. We've
reused a modified version of it in this project. See Jalview's own build system for the latest version
of the plugin if you want to create your own Java2Script transpiled tools. Thanks also to Bob Hanson
for all things SwingJS.
 

