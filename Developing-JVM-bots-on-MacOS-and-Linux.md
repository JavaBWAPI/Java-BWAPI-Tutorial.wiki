Developping JVM bots on MacOS/Linux is actually quite easy as the generated jar's are platform independant.

This makes it easy to: 
 - **code** & **compile** on MacOS/Linux
 - **run** `StarCraft`, `Chaoslauncher`and the `jar` in [wine](https://www.winehq.org/)

## 1) Installing required packages
### wine
Install `wine` for your operating system by following the instructions [here](https://wiki.winehq.org/Download)
Any recent (4.0+) version should work.

```bash
$ wine --version
wine-5.0
```

If you don't have a `.wine` folder in your home folder yet. You can generate one using
```bash
$ winecfg
```

**Note**
From MacOS Catalina on, 32-bit binaries are not supported anymore.

However you can still use `wine` by running the command `wine64` instead:
```bash
$ brew cask install xquartz
...
$ brew cask install wine-stable
...
$ wine64 --version
wine-5.0
$ wine64 something  # to generate the .wine folder
```

### starcraft
Follow the instructions [here](https://github.com/JavaBWAPI/Java-BWAPI-Tutorial/wiki/Setup/_edit#1-starcraftbroodwar-1161)

But move everything to `.wine/drive_c/starcraft/` instead
```bash
$ pwd
/home/user/.wine/drive_c  # home/user might look different on MacOS
$ cd starcraft/
$ ls
APM_check        EditLocal.dll  maps             SEditESP.loc   STARDAT.MPQ
battle.snp       iccscbn.icc    nocd1151.bwl     SEditFRA.loc   StarEdit.cnt
bncache.dat      iccwc3.icc     patch_rt.mp_     SEditITA.loc   StarEdit.exe
BnetLog.txt      install.ex_    patch_rt.mpq     SEditPTB.loc   StarEdit.hlp
BNUpdate.exe     InstCC.exe     patch.txt        SEditPTG.loc   storm.dll
bnupdate.log     JoinAlert.wav  ReadMe.txt       SETUP.EXE      unins000.dat
BROODAT.MPQ      Launcher.exe   RepAnalyser.dll  Smackw32.dll   unins000.exe
BwarInst.log     License.html   Riched20.dll     standard.snp   w3lh.dll
Chaosplugin.bwl  Local.dll      SEditDEU.loc     StarCraft.exe
characters       __log.txt      SEditENU.loc     StarCraft.mpq
```

### bwapi
Download the latest compatible [bwapi](https://github.com/bwapi/bwapi/releases) installer.

And run it with
```bash
$ wine BWAPI_Setup.exe
```
Select StarCraft from your wine `C:/` drive when prompted.


Follow the the [remaining Chaoslauncher instructions](https://github.com/JavaBWAPI/Java-BWAPI-Tutorial/wiki/Setup/_edit#22-chaoslauncer) from the main tutorial.

### openjdk
Download and install the Java JDK 8 **Windows** variant
(I recommend getting a recent build from [AdoptOpenJDK](https://adoptopenjdk.net/)

And install it via `wine`
```bash
$ wine start OpenJDK8U-jdk_x64_windows_hotspot_8u242b08.msi
```
**note:** the `start` after `wine` in the command is to open an `msi` installer

You can check it installed correctly by looking in your `wine` `C:/` drive
```bash
$ pwd
/home/user/.wine/drive_c/Program Files/AdoptOpenJDK/jdk-8.0.242.08-hotspot
$ ls
ASSEMBLY_EXCEPTION  demo     jre  LICENSE  sample   THIRD_PARTY_README
bin                 include  lib  release  src.zip
$ cd jre/bin
$ wine java.exe -version
openjdk version "1.8.0_242"
OpenJDK Runtime Environment (AdoptOpenJDK)(build 1.8.0_242-b08)
OpenJDK 64-Bit Server VM (AdoptOpenJDK)(build 25.242-b08, mixed mode)
```

### maven (optional)
This tutorial uses [maven](https://maven.apache.org/install.html) to build the `jars`

Example installation commands 

**MacOS**
```bash
brew install maven
```
**Ubuntu**
```bash
sudo apt install maven
```

Now we should be good to go!

## 2) Coding & Building on MacOS/Linux
Let's create a small bot that displays `Hello World` in StarCraft based on the [jbwapi-template](https://github.com/JavaBWAPI/jbwapi-bot-template)

```bash
$ git clone https://github.com/JavaBWAPI/jbwapi-bot-template.git
Cloning into 'jbwapi-bot-template'...
remote: Enumerating objects: 14, done.
remote: Counting objects: 100% (14/14), done.
remote: Compressing objects: 100% (9/9), done.
remote: Total 14 (delta 1), reused 10 (delta 1), pack-reused 0
Unpacking objects: 100% (14/14), done.
$ cd jbwapi-bot-template
$ mvn package
[INFO] Scanning for projects...
[INFO] 
[INFO] ---------------------< org.jbwapi:jbwapi-template >---------------------
[INFO] Building jbwapi-template 1.0-SNAPSHOT
[INFO] --------------------------------[ jar ]---------------------------------

...

[INFO] ------------------------------------------------------------------------
[INFO] BUILD SUCCESS
[INFO] ------------------------------------------------------------------------
[INFO] Total time:  44.924 s
[INFO] Finished at: 2020-03-04T14:48:47-05:00
[INFO] ------------------------------------------------------------------------
```

**Run your bot**
(change USERNAME to your username, path may differ on different operating systems)
```
$ wine /home/USERNAME/.wine/drive_c/Program\ Files/AdoptOpenJDK/jdk-8.0.242.08-hotspot/jre/bin/java.exe -jar target/jbwapi-template-1.0-SNAPSHOT-jar-with-dependencies.jar
```

**Run Chaoslauncher**

```
$ wine /home/USERNAME/.wine/drive_c/users/USERNAME/BWAPI/Chaoslauncher/Chaoslauncher.exe
```

Start a game, and *voila*, there should be "Hello World" written somewhere on the StarCraft screen!

![Ubuntu Example](https://github.com/JavaBWAPI/Java-BWAPI-Tutorial/blob/master/tutorial/images/unix/ubuntu-example.png)


You can edit/modify build your own bot out of this template. You'll probably also want to create a little script that executes building and running the jar & chaoslauncher via wine to make everything a little easier

I hope this tutorial was helpful and have fun creating your own bot on Mac or Linux!


