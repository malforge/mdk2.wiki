## Prerequisites
1. Make sure your Visual Studio is at least version `17.10`.
   * Open Visual Studio.
   * Open the `Help` menu and select `About Microsoft Visual Studio`.  
   ![Visual Studio help menu highlighting the About item](https://github.com/malforge/mdk2/assets/4653628/c69eab80-09d6-4d4c-b168-eb7380efa7aa)  
   ![Visual Studio About screen showing version highlighted](https://github.com/malforge/mdk2/assets/4653628/cbdaf733-5bf9-4300-b26e-b505bcc095e5)  

2. Make sure you have installed the .NET desktop development workload.
   * Open Visual Studio Installer.
   * Select `Modify` on your Visual Studio 2022 installation
   ![image](https://github.com/user-attachments/assets/6d45d636-2d2b-4218-b5ab-42d8f75b360f)  
   * In the `Workloads` tab, Find `.NET desktop development workload` and make sure it is checked.   
   ![image](https://github.com/user-attachments/assets/c83e05fe-2665-4951-a52b-290cedea94fa)
   * If changes are necessary, press the `Modify` button in the lower right. Once it has done its thing, your copy should be ready for MDK.   
   ![image](https://github.com/user-attachments/assets/48d04178-3328-4f6a-9da1-7f2cc2a8aa83)  

## Installing MDK

1. Install the DotNet New template package.
   * Make sure to close Visual Studio before this step.
   * Open a Terminal window by pressing the Windows/Start button and typing `Terminal` (or `Command Prompt` if you prefer) 
   ![Start menu showing Terminal and Command Prompt highlighted](https://github.com/malforge/mdk2/assets/4653628/f6d70f83-3869-4aa6-9cf1-fbe8d68510f1)  
   * Type `dotnet new install Mal.Mdk2.ScriptTemplates` and press `enter` 
   ![image](https://github.com/malforge/mdk2/assets/4653628/09ad40eb-3dc8-45ac-af50-f4157e89cb83)

2. Open Visual Studio again. Press "Create a new project". 
   When you search for MDK now, you will find these two projects.  
   ![image](https://github.com/malforge/mdk2/assets/4653628/53268e3c-2d50-4df7-88de-6e6341c66992)  
   PS: The URL you see in the image (https://github.com/malware-dev/MDK-SE) has been superceded by https://github.com/malforge/mdk2.  
