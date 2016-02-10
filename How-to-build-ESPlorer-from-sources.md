# ESPlorer build from sources
The latest ESPlorer release jar doesn't include multi file upload. If you want this, you have to build from the sources in github. Here's how I did it.

1. Install Netbeans 8.1, download from [here](https://netbeans.org/downloads/). I used the "All", but I think Java SE should be enough.
2. Install JDK 1.7 (I wasn't able to use JDK 1.8), download from [here](http://www.oracle.com/technetwork/java/javase/downloads/jdk7-downloads-1880260.html).
3. Download rsyntaxtextarea 2.5.6.jar (I wasn't able to use any other version) from [here](http://mvnrepository.com/artifact/com.fifesoft/rsyntaxtextarea/2.5.6), put it somewhere and remember where (e.g.: inside the ESPlorer root dir)
4. Open the project.properties file in a texteditor, and edit file.reference.rsyntaxtextarea-2.5.6.jar to point to where you put rsyntaxtextarea 2.5.6.jar 
5. Open netbeans
6. Open the ESPlorer project, you should get an error about the JDK platform
7. Click resolve, add platform
8. Add the JDK 1.7 dir, and where it says Name you should see "JDK 1.7", rename that to "JDK1.7" (notice the lack of a space), close the dialog
9 press F11 to build
10. The ESPLorer .jar should be under the dist subdir