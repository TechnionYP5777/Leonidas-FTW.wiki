To join the project, cut and paste into your shell

```sh
 cat man
 which man
 who dead
```

** Last Joiner Policy ** 
As you can understand most of us do not join/leave the project on a daily basis. This means that this page is doomed to be obsolete. It is always the responsibility of a new joiner to follow the instructions in this page, and if they fail, fix them. In fact, if you used the page, you should almost always update it.


Compiling and running the plugin

**CURRENT VERSION:**

-Download IntellliJ community edition 2016.2.x 

-Download and install the latest JDK (1.8.X) fit for your system form here:
http://www.oracle.com/technetwork/java/javase/downloads/index.html

-open the project, wait for intellij to finish all background loading.

Go to file-> project structure, and under Project SDK hit new->intellij platform plugin SDK:

 
![image](https://cloud.githubusercontent.com/assets/16507852/20651386/44ce8abe-b4ed-11e6-819e-d8d87251f7d6.png)

In the opened window select the installation folder of your intelliJ, hit ok:
![image](https://cloud.githubusercontent.com/assets/16507852/20651388/4d95ba64-b4ed-11e6-817a-4b9db7c841d4.png)

 
-when prompted to choose a JDK, choose the one you have just installed :
![image](https://cloud.githubusercontent.com/assets/16507852/20651389/511a2d28-b4ed-11e6-8852-93df1c35abcd.png)

 
-set your project’s SDK as the newly created sdk:
![image](https://cloud.githubusercontent.com/assets/16507852/20651391/551868e0-b4ed-11e6-9a38-1d25280fb625.png)
 
-also make sure your project language level is 8 (in the same window).

-clone the source code of intelliJ community edition to your machine, using the following git command:
 
![image](https://cloud.githubusercontent.com/assets/16507852/20651393/5af45512-b4ed-11e6-8aa5-4905ee48a9a8.png)

**--depth 1 is super important! You don’t want to be spending two days cloning!**
Cloning the source code is needed in order to use the IntelliJ libraries such as PSI.

-still under the project structure window, choose SDKs, select the newly created SDK, hit the sourcepath tab, and click the + to add sources to the project:
 
![image](https://cloud.githubusercontent.com/assets/16507852/20651399/681d9744-b4ed-11e6-8449-25174fe83c06.png)

Select the folder where you cloned the intelliJ community source code，and choose all of the files:
 
![image](https://cloud.githubusercontent.com/assets/16507852/20651400/6b2e366e-b4ed-11e6-9198-aa6766dad530.png)

Hit apply and ok.

-again, in the project structure window, choose modules, choose the intellij-spartanizer project, go to the dependencies tab, and make sure the default module sdk is the one we have created:
 
![image](https://cloud.githubusercontent.com/assets/16507852/20651402/72dfe09c-b4ed-11e6-949d-fe3d14662045.png)


All done! You should be able to run the project! When running an intellij plugin project, the result is the spawning of another intellij, containing the plugin!
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>


**ECLIPSE VERSION (OBSOLETE)**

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
