You need a Java 21 JDK, installed before you start. Download EventTrail's source code from GitHub (Code, then Download ZIP) and unpack it, or clone the repository. Then open a terminal in that folder. The Gradle wrapper in it downloads Gradle itself.

Windows:

~~~
.\gradlew.bat build
~~~

Linux and macOS:

~~~
./gradlew build
~~~

The first build downloads Gradle, NeoForge and the Minecraft development files, so it needs internet access and takes several minutes. The mod jar is written to `neoforge/build/libs/` as `EventTrail-neoforge-1.21.1-<mod version>.jar`, and that folder holds only this jar.
