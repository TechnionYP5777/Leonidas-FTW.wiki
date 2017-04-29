## under construction ##

make sure you have the latest version of eclipse IDE (neon.3 as of writing this)

You should download and install the eclipse gradle buildship plugin. it should already be installed, but you must update it to it's latest version via help->eclipse marketplace:
![](https://image.ibb.co/bwxFgQ/Screenshot_from_2017_04_28_19_18_14.png)
after the installation of the plugin, import the project using File->imort->existing gradle project:
![](https://image.ibb.co/jZTMMQ/Screenshot_from_2017_04_28_19_19_38.png)
after the porject finished importing, there should be errors in the resources and testResources folders.
![](https://image.ibb.co/dmJcvk/Screenshot_from_2017_04_29_14_39_20.png)
 these errors appear due to a bug in the buildship plugin that doesn't cause the resources to be ignored. fixing this is easy though.
right click the resources folder