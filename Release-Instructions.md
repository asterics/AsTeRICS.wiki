This page describes how to build an AsTeRICS installation executable for a new release.
You can find related files and scripts in the folder [Installer](https://github.com/asterics/AsTeRICS/tree/master/Installer).

1. Check that all Version numbers of the ARE, ACS and in the Installer script (Installer/setup.iss) are up to date. The best way to edit the setup.iss file is to use [Inno Setup](http://www.jrsoftware.org/isinfo.php)
2. copy the make_release_packages.bat file from the folder [Installer] (https://github.com/asterics/AsTeRICS/tree/master/Installer) to a temporary folder (from now on called "release folder") which will be the target folder for the generated setup.exe file. This should be outside the repository.
3. download the newest version of the DotNet 4.0 offline installer from [here](http://download.microsoft.com/download/9/5/A/95A9616B-7A37-4AF6-BC36-D6EA96C8DAAE/dotNetFx40_Full_x86_x64.exe) and copy it in the release folder. Rename it to dotNetFx40_setup.exe
4. install the newest JRE7 32 Bit version on your system and copy the jre7 folder, found in Program Files/java on your computer, to the release folder and rename it to java. 
5. download the newest version of the Microsoft Visual C++ 2010 Redistributable Package (x86) from [here](https://www.microsoft.com/de-de/download/details.aspx?id=5555) and copy it to the release folder. Filename must be vcredist_x86.exe
6. start the make_release_packages.bat script to start the build process and follow the instructions in the terminal window
7. the script now checks out the master branch of the AsTeRICS git repository and builds the setup.exe file.
Normally after a few minutes the script finishes and you have a new shiny AsTeRICS installer executable in the release folder
8. When the setup file works as expected you can tag the release in the github repository. To do so go to the [release page](https://github.com/asterics/AsTeRICS/releases) of AsTeRICS and click on "Draft a new Release". The following dialog is self-explanatory. If not visit the [github help](https://help.github.com/articles/creating-releases/) for further details.


