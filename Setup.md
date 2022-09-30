To setup the environment to write our bot we will need

## 0) Windows
It is recommended to develop your bot on Windows, as everything is native on it. However using `wine` you don't have to, see this [tutorial](https://github.com/JavaBWAPI/Java-BWAPI-Tutorial/wiki/Developing-JVM-bots-on-Linux-and-MacOS)

## 1) StarCraft:Broodwar 1.16.1
At the moment Remastered is **not** yet supported, the only working version is 1.16.1. You can however run v1.16.1 alongside Remastered without needing to uninstall Remastered

For this tutorial from now on, when referred to **StarCraft** it will mean **StarCraft:Broodwar v1.16.1**

If you do not own the correct StarCraft version you can download it (AT YOUR OWN RISK):
 - using this [link](http://www.cs.mun.ca/~dchurchill/starcraftaicomp/files/Starcraft_1161.zip) provided by David Churchill (from [UAlbertaBot](https://github.com/davechurchill/ualbertabot/wiki/Installation-Instructions))
 - **or** this [link](http://files.theabyss.ru/sc/starcraft.zip) provided by [iccup](https://iccup.com/sc_start.html)

 
In this tutorial we have StarCraft installed in `C:\starcraft\`
![](https://github.com/JavaBWAPI/Java-BWAPI-Tutorial/raw/master/tutorial/images/setup/01.starcraft-install.png)

## 2) BWAPI & Chaoslauncher
To start writing our bot we will need to download [BWAPI](https://github.com/bwapi/bwapi) which will let us interface with the game. This will also install the **Chaoslauncher** for us, which lets us inject BWAPI and run StarCraft automatically once everything is correctly setup.

### 2.0) 2017 Redistributable
First if not installed, install the [Microsoft Visual C++ 2017 Redistributable](http://www.cs.mun.ca/~dchurchill/starcraftaicomp/all_vcredist_x86.zip) as this is a required dependency to make BWAPI work.

### 2.1) BWAPI v4.4.0
For this tutorial we will be using [BWAPI v4.4.0](https://github.com/bwapi/bwapi/releases/tag/v4.4.0) as this is the latest version that [JBWAPI](https://github.com/JavaBWAPI/JBWAPI) currently supports. Download the [installer](https://github.com/bwapi/bwapi/releases/download/v4.4.0/BWAPI_Setup.exe) and install it using the default configuration

We might need to point it to where we installed StarCraft, select `C:\starcraft`

![](https://github.com/JavaBWAPI/Java-BWAPI-Tutorial/raw/master/tutorial/images/setup/02.missing-starcraft.png)![](https://github.com/JavaBWAPI/Java-BWAPI-Tutorial/raw/master/tutorial/images/setup/03.locate-starcraft.png)

Now we just continue using the default configuration, if everything went correctly we should get asked if we want to launch the **Chaoslauncher**, which we want to. If any issues arise in the following steps using the Chaoslauncher, try starting it with admin privileges.

![](https://github.com/JavaBWAPI/Java-BWAPI-Tutorial/raw/master/tutorial/images/setup/04.launch-chaoslauncher.png)

### 2.2) Chaoslauncer
In the Chaoslauncher, tick the boxes `BWAPI 4.X.Y. Injector [RELEASE]` to inject BWAPI and `W-MODE 1.02` to launch StarCraft windowed. Optionally you can also check `APMAlert (1.16.1)` to view your APM

![](https://github.com/JavaBWAPI/Java-BWAPI-Tutorial/raw/master/tutorial/images/setup/05.inject-bwapi.png)

Next go to the `Settings` tab in the Chaoslauncher and **un**tick the `Warn about missing adminprivileges` box and hit `OK`

![](https://github.com/JavaBWAPI/Java-BWAPI-Tutorial/raw/master/tutorial/images/setup/06.dont-warn-admin.png)

Now just hit `Start` and if everything went correctly we should now see StarCraft!

![](https://github.com/JavaBWAPI/Java-BWAPI-Tutorial/raw/master/tutorial/images/setup/07.first-boot.png)

You can safely close StarCraft now

### 3) Java JDK & IDE
For this tutorial we will be using Java8 & IntelliJ, but any later Java version and other IDE ([Eclipse](https://www.eclipse.org/) etc.) should also work

### 3.1) Java
If not installed download the latest [Java 8 JDK](https://adoptium.net/temurin/releases?version=8) and install it using the default configuration (newer JDK's might work, but may need some [changes](https://github.com/JavaBWAPI/Java-BWAPI-Tutorial/wiki/Setup/#note) in the settings

![](https://github.com/JavaBWAPI/Java-BWAPI-Tutorial/raw/master/tutorial/images/setup/08.java.png)

(did you know that **3 Billion Devices Run Java** :D)

### 3.2) IntelliJ IDE
If not installed download and install an IDE like [IntelliJ Community](https://www.jetbrains.com/idea/download/#section=windows)

![](https://github.com/JavaBWAPI/Java-BWAPI-Tutorial/raw/master/tutorial/images/setup/09.intellij.png)

## 4) Launching our bot using **JBWAPI**
In IntelliJ (or your preferred IDE) create a `New Project` (**or** clone an existing one)

### 4.1) Initialise new project
For this tutorial we will be using [Maven](https://maven.apache.org/) project management tool (but you can also use other tools like [Gradle](https://gradle.org/) etc.). Select Maven and 1.8 as project SDK. Next give your project a name (ArtifactId) and groupname (GroupId)

![](https://github.com/JavaBWAPI/Java-BWAPI-Tutorial/raw/master/tutorial/images/setup/10.new-project.png)

### 4.2) Adding **JBWAPI**
We should now see a very minimal `pom.xml` (the `pom` lets us configure our project, add libraries etc.)

![](https://github.com/JavaBWAPI/Java-BWAPI-Tutorial/raw/master/tutorial/images/setup/11.pom.png)

Next follow the `usage` instructions in the [JBWAPI Readme](https://github.com/JavaBWAPI/JBWAPI/blob/develop/README.md#usage) to add JBWAPI as a library.

It should look similar to the following 
```xml
?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>

    <groupId>org</groupId>
    <artifactId>examplebot</artifactId>
    <version>1.0-SNAPSHOT</version>

    <repositories>
        <repository>
            <id>jitpack.io</id>
            <url>https://jitpack.io</url>
        </repository>
    </repositories>

    <dependencies>
        <dependency>
            <groupId>com.github.JavaBWAPI</groupId>
            <artifactId>JBWAPI</artifactId>
            <version>UPDATE-THIS-TO-LATEST-VERSION</version>
        </dependency>
    </dependencies>

</project>
```

![](https://github.com/JavaBWAPI/Java-BWAPI-Tutorial/raw/master/tutorial/images/setup/12.jbwapi.png)

Be sure to either **Import Changes** or **Enable Auto-Import** for Maven when IntelliJ asks for this!

### 4.3) Creating our bot
In `src/main/java` create a new Class named `ExampleBot` or whichever name we want (just edit the code accordingly) and add the following code to the new Class.

```Java
import bwapi.BWClient;
import bwapi.DefaultBWListener;
import bwapi.Game;

public class ExampleBot extends DefaultBWListener {
    BWClient bwClient;
    Game game;

    @Override
    public void onStart() {
        game = bwClient.getGame();
    }

    @Override
    public void onFrame() {
        game.drawTextScreen(100, 100, "Hello World!");
    }

    void run() {
        bwClient = new BWClient(this);
        bwClient.startGame();
    }
    
    public static void main(String[] args) {
        new ExampleBot().run();
    }
}
```
If we now run the program by hitting the small green arrow button next to our Main method we should get `Game table mapping not found` in a loop

![](https://github.com/JavaBWAPI/Java-BWAPI-Tutorial/raw/master/tutorial/images/setup/13.bot.png)

Now you can stop the bot (by hitting the red button in the topright corner) because we still need to do some tiny steps before everything works

#### Note
If you are using a JVM with a version 9+, make sure to use JBWAPI v2.0+.

If you have an error while compiling you can try to **disable** the `--release` setting

![](https://raw.githubusercontent.com/JavaBWAPI/Java-BWAPI-Tutorial/master/tutorial/images/setup/13.note.png)

### 4.4) Setting up bwapi.ini
To automate running our bot too run against the builtin AI on a specific map we have to edit the `bwapi.ini` file. Otherwise you will always need to select everything (map, players etc.) manually every time.

You can find `bwapi.ini` in `C:\starcraft\bwapi-data\`.

![](https://github.com/JavaBWAPI/Java-BWAPI-Tutorial/raw/master/tutorial/images/setup/14.bwapi.ini.png)

Open the file with for example Notepad and paste the following setup
```ini
[auto_menu]
auto_menu = SINGLE_PLAYER
pause_dbg = OFF
lan_mode = Local Area Network (UDP)
auto_restart = ON
% choose a map that exists in the maps folder
map = 'maps/BroodWar/ICCup Destination 1.1.scx'
game =
mapiteration = RANDOM
race = Terran
enemy_count = 1
enemy_race = Terran
game_type = MELEE
wait_for_min_players = 2
[starcraft]
sound = OFF
screenshots = gif
drop_players = ON
```

Change the `map`, `race` and `enemy_race` to your liking.

Now **Run** your bot again

Close and restart the Chaoslauncher (also make sure StarCraft is closed), if you can't find the Chaoslauncher it should be installed under `C:/Users/USERNAME/BWAPI/Chaoslauncher/`

Simply hit `Start` and voila!

![](https://github.com/JavaBWAPI/Java-BWAPI-Tutorial/raw/master/tutorial/images/setup/15.everything.png)

You can **un**tick the `Show tips at startup` if you get this message.

If everything went correctly you should now see `Hello World!` somewhere on the map.

![](https://github.com/JavaBWAPI/Java-BWAPI-Tutorial/raw/master/tutorial/images/setup/16.helloworld.png)

## 5) End
If you followed this very convoluted hello world tutorial very precisely but still got errors on the way please create an [issue](https://github.com/JavaBWAPI/Java-BWAPI-Tutorial/issues) precisely describing the error and on which step you got it.

Our adventure continues in the next tutorial where we will start to [Gather](https://github.com/JavaBWAPI/Java-BWAPI-Tutorial/wiki/Gather) some minerals and explore the JBWAPI API, see you there!

[← previous](https://github.com/JavaBWAPI/Java-BWAPI-Tutorial/wiki) | [next →](https://github.com/JavaBWAPI/Java-BWAPI-Tutorial/wiki/Gather)