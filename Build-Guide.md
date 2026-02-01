1. Start by going to this link and downloading the Community edition of Visual Studio 2022:

[https://visualstudio.microsoft.com/downloads/](https://visualstudio.microsoft.com/downloads/)

2. Launch the downloaded installer, and in the window that pops up, scroll down until you find "Desktop development with C++" and enable it. Then click "Install". 

3. When prompted to sign in, click "Skip this for now" and set your colour scheme preference for the editor. 

4. Select "Clone a repository" and then in the "Repository location" field enter:

[https://github.com/trybuchet/smash-soda](https://github.com/trybuchet/smash-soda)

Select your preference for where you want the files downloaded to in the "Path" field. Then click "Clone".

5. When you are ready to build, below the top menu bar you should see a dropdown menu with "Debug" selected. Change this to "Release", and the dropdown next to it, set the architecture for your PC (x64 is 64 bit, x86 is 32 bit). If you are unsure, press the Windows key and the Pause Break key at the same time. In the window that pops up, it will tell you under "System Type". 

6. Press CTRL + B or click the green play button. Soda should now start building (might take a while!) 

7. The built Smash Soda will go inside the folder you save the cloned repository too, inside the "x64" folder, and then inside the "Release" folder. 

8. Ensure you have the latest version of ViGEmbus (this is what Soda uses for the controller stuff!).

[https://github.com/nefarius/ViGEmBus/releases](https://github.com/nefarius/ViGEmBus/releases)

9. If you want to be able to use the new overlay system, then inside the root directory (where the SmashSoda.exe file is), create a new folder called "overlay". 

10. Download the standalone Smash Soda overlay application from here ( the Smash-Soda-Overlay-x64-v1.0.zip file):

[https://github.com/MickeyUK/smash-soda-overlay/releases](https://github.com/MickeyUK/smash-soda-overlay/releases)

Extract it's contents to the overlay folder.