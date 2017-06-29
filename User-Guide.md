## User Guide
  Whenever a tip is suggested to your code it will be marked blue:

  ![image](https://cloud.githubusercontent.com/assets/15859817/26761892/775ef77e-4940-11e7-8c11-d47e09b08e3f.png)
- Enable tips by pressing **Alt + Enter** (for Windows / Linux users) or **Cmd + Enter** (for OSX users)
  or by clicking the yellow light bulb
  ### Leonidas Menu

  ![image](https://user-images.githubusercontent.com/15860047/27688277-b4b079c6-5ce2-11e7-9bd5-3d3576a9a29f.png)
  
by selecting the Leonidas menu, you can optimize your use :
- **Disable / Enable Spartanization on current file**
- **Disable / Enable Nano patterns**
- **Spartanize current file**
- **Playground** - An environment you can test the spartanization rules without affecting your project files!
- **Toolbox Controller** - Here you can customize your plugin by choosing the tippers you want to be notified on and those you rather not to apply. Also, you can customize some of our tippers to your own style!
- **Spartanize entire project**
- **Add SpartanizerUtils file** - by adding this file to your project, you can use our Nano-patterns tippers (information about them can be found here*************)
- **Add New Tipper** - Add your own tippers to the plugin using Leonidas language. (information about the language can be found here**************)
- **Analyze File** - find out what tippers are available for the current file your'e working on and jump right to them!

### Nano patterns - **************remove from here***************
Some of our code transformations will change your code to methods we created.
in order for that to compile, a file named SpartanierUtils.java will be added to your project and an import will be added to your current file to make the transformation legal.
You can see the implementation of these methods inside the .java file added to your project but this is a "read only" file.