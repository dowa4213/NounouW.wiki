# Make JRE8 the default Mathematica JRE
The backend of NounouW ([nounou](https://github.com/ktakagaki/nounou)) is written in Java/Scala. Since it is compiled against Oracle JRE8 and most modern Mathematica versions still ship with JRE7 as default, you will have to set your Mathematica installation to use a version 8 JVM, as follows.

You can check your Mathematica Java version like so:

`````Mathematica
In[2]:= << JLink`

In[1]:= ShowJavaConsole[]

Out[1]= JLink`Objects`vm1`JavaObject16307552669138945
`````

The resulting J/Link Java Console window should show something like the following:

(here, I have already set JVM to version 8 (i.e. ```Java version 1.8.0_91```, using the following instructions).
`````
J/Link version 4.9.1
Java version 1.8.0_91  Java HotSpot(TM) 64-Bit Server VM
-------------------------

`````

* Download Java SE 8 from Oracle [here](http://www.oracle.com/technetwork/java/javase/downloads/) and install
* Set Mathematica system JVM to this new installation by adding like the following code to any one of the standard Mathematica ```init.m``` files present in your system. You can find the location of these files [here](http://reference.wolfram.com/language/ref/file/init.m.html). Of course, you need to provide the correct path in a format appropriate for your system.

`````Mathematica
<<JLink`;
SetOptions[ InstallJava, CommandLine->"C:\\Program Files\\Java\\jre8\\bin\\java.exe"];
SetOptions[ ReinstallJava, CommandLine->"C:\\Program Files\\Java\\jre8\\bin\\java.exe"];
`````

# Make JRE8 the default Mathematica JRE (Alternative)
It seems that some issues with "init.m" paths may cause the Mathematica JRE to revert, even if it is set as in the previous section. One easier method reported by @dowa4213 is to just replace the standard JRE within the mathematica installation with a JRE8 copy. To do this, he just copied all JRE system files from ```C:\Program Files\Java\jre1.8.0_101``` to ```C:\Mathematica\SystemFiles\Java``` on his Windows-based system.

This probably isn't the recommended method, and it will probably need to be redone with all major version updates, but that may be an easier way if you are having problems.


# Download necessary packages from Github
Download the following packages from github. The recommended way is to clone the packages using ```git clone``` or a graphical interface, so that you can update them easily in the future. The necessary packages are:

- [NounouW](http://github.com/ktakagaki/NounouW): main package. This also includes a recent copy of *.jar files and dependencies for the ```[nounou](https://github.com/ktakagaki/nounou)``` Java adapter.

     1. (For end users who will not make changes to the application) Clone the git repository (clone address [https://github.com/ktakagaki/NounouW.git](https://github.com/ktakagaki/NounouW.git) ), using ```git clone``` or a graphical interface. The ```master``` branch, which will show by default, is the deployment version. This is not the most cutting-edge version, but is packaged with the minimum necessary files/documentation for the application to function.

     2. (For users who will make changes to the application, and may file a pull request a some point) Clone the repository (as described above in 1.), but switch to the ```dev``` branch after cloning. The ```dev``` branch contains metafiles and documentation sources which are necessary for development. This ```dev``` branch is deployed periodically to the ```master``` branch using [Wolfram Workbench](https://www.wolfram.com/products/workbench/).

- [HokahokaW](http://github.com/ktakagaki/HokahokaW): utility package which provides several file-related and graphic functions which are missing from Mathematica. 
     - Follow installation instructions [here](https://github.com/ktakagaki/HokahokaW/wiki/Installing-HokahokaW).

- [ffmpeg-mathematica](http://github.com/ktakagaki/ffmpeg-mathematica): uses ffmpeg to provide better video I/O for Mathematica (faster, more different file formats available). This package should be integrated into HokahokaW at some point. (clone address [https://github.com/ktakagaki/ffmpeg-mathematica.git](https://github.com/ktakagaki/ffmpeg-mathematica.git) )

# ~~Place packages on Mathematica path~~ 
### This method is now deprecated; follow instructions in next section.
~~Once you clone the above packages, you need to place them on the Mathematica system path, so that they can be accessed by the Mathematica kernel. For this, you will edit [one of the ```init.m``` files](http://reference.wolfram.com/language/ref/file/init.m.html), as you did in the first section for the JVM.~~    

`````Mathematica
AppendTo[$Path,"C:\\prog\\_w\\HokahokaW"];
AppendTo[$Path,"C:\\prog\\_w\\NounouW"];
AppendTo[$Path,"C:\\prog\\_w\\FFmpeg"];
`````
~~These directories should point to the Git root directory as follows:
(note the backslash escape character ```"\\"```. The package intialization file will, in this case, be found by Mathematica in the location: ```C:\prog\_w\NounouW\NounouW\Kernel\init.m```).~~

![](images/NounouWInstallationDirectory.png)

# Install necessary packages

Choose File-Install to install all three applications on your Mathematica installation, and to register them in the documentation center.

![](images/InstallMenuCommand.png)

The following dialog should appear. Choose "Application" for type of item, and select the source as the directory from the dropdown. Be sure to choose the internal NounouW directory, which is nested in the git root directory. This is important because Mathematica will try to find either ```NounouW.m``` or ```NounouW/Kernel/init.m``` within its path.

![](images/InstallWindowNouNouW.PNG)

![](images/NounouWApplicationDirectory.png)

This command simply copies the application into the standard application directory (```FileNameJoin[{$UserBaseDirectory, "Applications"}]```, which on Windows will be something like ```C:\Users\ktakagaki\AppData\Roaming\Mathematica\Applications```), before registering the application in the Documentation Center. Since it is mainly just a copying to an internal directory, this process will need to be repeated each time the application is updated or a new version is pulled from Github.

# Check installation

You can check that documentation is successfully registered by opening a new notebook, typing "nounouw" (note that the Documentation Center can search case insensitively), clicking on this word, and pressing the ```F1``` key. This should give the a help screen like the following:

![](images/HokahokaWHelpScreen.png)

To test functionality, you can further open a new notebook and evaluate the following:

![](images/TestNounouWInstallation.png)

Run the standard ```toString``` function off of the ```NounouW``` accessor static object, which is loaded as the Mathematica variable ```NN```:
`````Mathematica
In[2]:= NN`toString[]

Out[2]= "Welcome to nounou, a Scala/Java adapter for neurophysiological data.
Last GIT info from file resource: NNGit.gson.txt
  + current HEAD is: 1a58c41332bd336e036338dfedc8b6c19c080f3e
  + current branch is: master
  + remote names are: https://github.com/ktakagaki/nounou.git, 
https://github.com/slentzen/nounou.git, 
https://github.com/dowa4213/nounou.git"
`````