# Creating a New Project
This page will show you how to create a new Intellij project and import your Arma 3 Mission file folder (*.altis, *.VR, etc.)

### Video walk-through
https://www.youtube.com/watch?v=BOkfMCutb7U

## Step 1 - Load Intellij and get to this screen.
Click on "Create a New Project"
![](http://i.imgur.com/dlbLsmE.png)

## Step 2 - Create an Empty Project
Click next once you have selected "Empty Project". You can create a project for an Arma mission from selecting "Arma Mission", but this way will make a little more sense. An empty project has no modules inside which is where the Arma mission would reside. If you were to click "Arma Mission" instead of "Empty Project", the project location **must** be the mission file folder (more on that later) and the module will automatically be created.
![](http://imgur.com/1Mcn1MW.png)

## Step 3 - Naming the project
This screen will prompt to give the project a name. The name can be anything you'd like. Notice the "Project location" text field. If you chose a non-empty project and instead chose "Arma Mission", this exact dialog would appear and that field is where the Arma mission file folder (i.e. something.altis) should be selected.
![](http://imgur.com/Jvd4DXA.png)

## Step 4 - Opening the Module creation dialog
![](http://imgur.com/NsBMV3X.png)
![](http://imgur.com/M7m7wo3.png)  

### _Step 4 - Alternate_
You can create a new module by closing the above dialog and going to File -> New -> Module.
![](http://imgur.com/ZZC1UEH.png)


## Step 5 - Creating a New Module
A module houses the mission file itself (SQF files, Header files, etc). Create a new module this way.
Select "Arma Mission" and click next.  
![](http://imgur.com/re1rV1P.png)

## Step 6 - Locating the Module Contents
Time to locate the module source directory. The module name can be anything you'd like.
![](http://imgur.com/Rzb6GOY.png)
![](http://imgur.com/llsidmp.png)  

![](http://imgur.com/PhKgY3I.png)  
**Click finish.**

## Step 7 - Done.
![](http://imgur.com/p5VpYRz.png)

All of your mission file contents should be loaded. You can see the .iml file created by Intellij that was mentioned earlier.
![](http://imgur.com/6wobSfo.png)