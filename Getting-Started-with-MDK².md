# Getting Started with MDK²

## Table Of Contents:  
[Getting Started using Visual Studio](#getting-started-using-visual-studio)  
[Getting Started using VSCode](#getting-started-using-vscode)  
Getting Started using Jetbrains Rider<!--[Getting Started using Jetbrains Rider](#getting-started-using-jetbrains-rider)-->  
Getting Started (Manual execution)<!--[Getting Started (Manual execution)](#getting-started-manual-execution)-->  

## Getting Started using Visual Studio

1. Make sure your Visual Studio is at least version `17.10`.
   * Open Visual Studio.
   * Open the `Help` menu and select `About Microsoft Visual Studio`.  
   ![Visual Studio help menu highlighting the About item](https://github.com/malforge/mdk2/assets/4653628/c69eab80-09d6-4d4c-b168-eb7380efa7aa)  
   ![Visual Studio About screen showing version highlighted](https://github.com/malforge/mdk2/assets/4653628/cbdaf733-5bf9-4300-b26e-b505bcc095e5)  

2. Install the DotNet New template package.
   * Make sure to close Visual Studio before this step.
   * Open a Terminal window by pressing the Windows/Start button and typing `Terminal` (or `Command Prompt` if you prefer) 
   ![Start menu showing Terminal and Command Prompt highlighted](https://github.com/malforge/mdk2/assets/4653628/f6d70f83-3869-4aa6-9cf1-fbe8d68510f1)  
   * Type `dotnet new install Mal.Mdk2.ScriptTemplates` and press `enter` 
   ![image](https://github.com/malforge/mdk2/assets/4653628/09ad40eb-3dc8-45ac-af50-f4157e89cb83)

3. Open Visual Studio again. Press "Create a new project". 
   When you search for MDK now, you will find these two projects.  
   ![image](https://github.com/malforge/mdk2/assets/4653628/53268e3c-2d50-4df7-88de-6e6341c66992)  
   PS: The URL you see in the image (https://github.com/malware-dev/MDK-SE) has been superceded by https://github.com/malforge/mdk2.  

## Getting Started using VSCode

1. Make sure you have installed DotNet 8.
   * Make sure to close VSCode before this step.
   * Open a Terminal window by pressing the Windows/Start button and typing `Terminal` (or `Command Prompt` if you prefer)  
   ![Start menu showing Terminal and Command Prompt highlighted](https://github.com/malforge/mdk2/assets/4653628/f6d70f83-3869-4aa6-9cf1-fbe8d68510f1)  
   * Type `dotnet --version` and press `enter`.  
   ![image](https://github.com/malforge/mdk2/assets/4653628/e5b5e1a6-ef7f-4a5d-8cba-ee7e062c8dc0)  
   If your version is _less_ than 8.0.0, you need to go to <https://dotnet.microsoft.com/en-us/download>. Any version at least 8 should do.

2. Install the DotNet New template package.
   * Make sure to close Visual Studio before this step.
   * Open a Terminal window by pressing the Windows/Start button and typing `Terminal` (or `Command Prompt` if you prefer)  
   ![Start menu showing Terminal and Command Prompt highlighted](https://github.com/malforge/mdk2/assets/4653628/f6d70f83-3869-4aa6-9cf1-fbe8d68510f1)  
   * Type `dotnet new install Mal.Mdk2.ScriptTemplates` and press `enter`  
   ![image](https://github.com/malforge/mdk2/assets/4653628/09ad40eb-3dc8-45ac-af50-f4157e89cb83)

3. Create your first script project
   * Open another Terminal window (or continue using the one you opened earlier)
   * Type `dotnet new mdk2pbscript -n MyFirstScript -o MyFirstScript  
   ![image](https://github.com/malforge/mdk2/assets/4653628/88843e20-8951-4a0f-bb7c-62967c4da5dd)

4. Open the project in VSCode
   * Open VSCode
   * Close any welcome dialogs or other stuff VSCode might throw at you  
   ![image](https://github.com/malforge/mdk2/assets/4653628/842d4602-9393-4f78-a5bf-43eb451a414a)  
   * Drag your new script folder into VSCode  
     VSCode may show you a dialog (you may have to actually select one of the code files, like `Program.cs`, before it does).    
     ![image](https://github.com/malforge/mdk2/assets/4653628/ac174c05-316b-4847-9c56-463fb74a151a)  
     You want this extension, install it and make sure it's active (it _should_ activate automatically when installed).
   * When you get back to the Explorer now, your project should be loaded and ready for you.

## Getting Started using Jetbrains Rider
   _... pending_

## Getting Started (Manual execution)
   _... installation currently unavailable_


