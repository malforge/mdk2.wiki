# Running MDK2 under linux
To run MDK2 under linux, you'll have to compile the mdk.exe program as a linux executable, then replace it in the ~/.nuget/packages/mal.mdk2.pbpackager directory. To do that clone [the mdk2 repo](https://github.com/malforge/mdk2) then change into it and run the following commands:
    > cd Source/Mdk.CommandLine
    > dotnet publish "Mdk.CommandLine.csproj" -c Release --self-contained false -r linux-x64 /p:PublishSingleFile=true /p:IncludeNativeLibrariesForSelfExtract=true -o "*Undefined*Binaries"

Your linux-compiled mdk.exe will be in `*Undefined*Binaries/mdk` (No `.exe`) and all you have to do now is copy it into `~/.nuget/packages/mal.mdk2.pbpackager/<version>/tools/mdk.exe` -- Overwriting the one that came from the nuget package download.

Note that to use it, you'll have to manually supply the location of space engineers' Bin64 folder, as well as your script locations using `<proj>.mdk.local.ini` as MDK2 can not auto-detect this under Linux.

- - -

A note from the developer: I don't run Linux anywhere, otherwise I might as well have supported Linux out of the box seeing how simple it is to make work. A big thank you to AmandaC on Discord for doing the research and writing the guide above.