# Installing NounouW

* Download
* Put in directory
* Set Java JVM to 8
  * The backend of NounouW ([nounou](https://github.com/ktakagaki/nounou)) is written in Java/Scala. Since it is compiled in JVM8 and most modern Mathematica versions still ship with JVM7 as default, you will have to set your Mathematica installation to use a JVM8, which you should install separately via the [oracle](http://java.com) site.
  * After installing JRE8, include something like the following code in any one of the Mathematica ```init.m``` files which are located in various user settings directories of your system. Of course, you need to provide the correct path in a format appropriate for your system.
`````Mathematica
<<JLink`;
SetOptions[ InstallJava, CommandLine->"C:\\Program Files\\Java\\jre8\\bin\\java.exe"];
SetOptions[ ReinstallJava, CommandLine->"C:\\Program Files\\Java\\jre8\\bin\\java.exe"];
`````

 