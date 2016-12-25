CURRENT VERSION:

-Download and install the latest JDK (1.8.X) fit for your system form here:
http://www.oracle.com/technetwork/java/javase/downloads/index.html

-open the project, wait for intellij to finish all background loading.

Go to file-> project structure, and under Project SDK hit new->intellij platform plugin SDK:

image

In the opened window select the installation folder of your intelliJ, hit ok:
image

-when prompted to choose a JDK, choose the one you have just installed :
image

-set your project’s SDK as the newly created sdk:
image

-also make sure your project language level is 8 (in the same window).

-clone the source code of intelliJ community edition to your machine, using the following git command:

image

--depth 1 is super important! You don’t want to be spending two days cloning!
Cloning the source code is needed in order to use the IntelliJ libraries such as PSI.

-still under the project structure window, choose SDKs, select the newly created SDK, hit the sourcepath tab, and click the + to add sources to the project:

image

Select the folder where you cloned the intelliJ community source code，and choose all of the files:

image

Hit apply and ok.

-again, in the project structure window, choose modules, choose the intellij-spartanizer project, go to the dependencies tab, and make sure the default module sdk is the one we have created:

image

All done! You should be able to run the project! When running an intellij plugin project, the result is the spawning of another intellij, containing the plugin!

ECLIPSE VERSION (OBSELETE)

first of all you will need to clone the project, here are a few important steps in the project's importing process.

**disclaimer:**
 all screenshots and menu items described were taken from intellij for mac, so it might look a little different on you machine. 

## Importing
After cloning the project, launch intellij and open the project by clicking _**import project**_ and choosing the  project folder.

Choose **_Import project from external model_** and mark **_Gradle_**:

[![Screen Shot 2016-12-13 at 23.16.05.png](https://s27.postimg.org/ibvc0jdwj/Screen_Shot_2016_12_13_at_23_16_05.png)](https://postimg.org/image/57prnulun/)

Now go on and press finish (no need to change other settings).

The following message might appear, make sure to uncheck the project:

[![Screen Shot 2016-12-13 at 23.22.09.png](https://s27.postimg.org/g9zg6c4lv/Screen_Shot_2016_12_13_at_23_22_09.png)](https://postimg.org/image/tqwep7exb/)

Now the Gradle will start importing jars needed for the project, it might take a while so don't be alarmed if it's not ready right away.

## Compiling and Running

In the view menu press _**View | Tool Windows | Gradle**_ : 

[![Screen Shot 2016-12-13 at 23.33.12.png](https://s30.postimg.org/4uhozcxcx/Screen_Shot_2016_12_13_at_23_33_12.png)](https://postimg.org/image/l5hsvo9ul/)

Now you will see the Gradle projects menu, to compile the plugin find _**Tasks | intellij | buildPlugin**_ and double click it:

[![Screen Shot 2016-12-13 at 23.34.36.png](https://s29.postimg.org/fwsw2cr6v/Screen_Shot_2016_12_13_at_23_34_36.png)](https://postimg.org/image/of2c6oxpf/)

When the compilation process finished double click _**Tasks | intellij | runIdea**_ to run the plugin:

[![Screen Shot 2016-12-13 at 23.38.34.png](https://s24.postimg.org/jb0wuky6d/Screen_Shot_2016_12_13_at_23_38_34.png)](https://postimg.org/image/jnsb0rgg1/)

A new instance of intellij will be launched, and this instance will be running the plugin!
You will be getting tips while writing your code in this window.
