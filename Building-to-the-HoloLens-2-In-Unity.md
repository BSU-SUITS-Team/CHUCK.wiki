## Prerequisites

Before building: you’ll need to download several packages in the Visual Studio Installer app. (I believe this list is comprehensive, but if you get a build error, you may need to Google/ChatGPT the error and potentially download additional components.)

### Workloads

- Game Development with Unity
- Desktop Development with C++
- Universal Windows Platform Development
- Game Development with C++

### Individual Components

- MSVC v143 ARM64 Build Tools
- MSVC v143 x64/x86 Build Tools
- Windows 10 SDK 19041+
- Windows 11 SDK 22621
- C++ UWP tools
- .NET Framework 4.8 SDK

## Build Steps

You can build to the HoloLens 2 from within Unity. There is some initial configuration setup for this to work.

### Initial Configuration

1.	Your build platform must be “Universal Windows Platform”.

2.	Build Settings:

        a.	Architecture: “ARM-64”

        b.	Build Type: “D3D Project”

        c.	Target SDK Version/Minimum Platform Version: Just make sure to use one you have installed. Latest version is probably fine.

        d.	Visual Studio Version: “Visual Studio 2022”

        e.	Build and Run On: “Remote Device (via Device Portal)

        f.	Build Configuration: “Release”

3.	You’ll be using the HoloLens 2’s device portal. You can confirm the Device Portal is up by going to the HoloLens 2’s IP address in your browser. This only works if they are on the same network, and using the school’s network seems to cause problems. Assuming the device is reachable, then enter the following:

        a.	Device Portal Address: The headset’s IP address. Ex: https://10.22.73.15/. You can find this as “IPv4 Address” in the Wi-Fi settings on the headset for the network you’re on.

        b.	Device Portal Username/Password. The username and password used to connect to the Device Portal. For the devices already set up, this should be username: “gimmpeer” and password: “secretnasa” without the quotes. If you factory reset the device, you can set this to whatever you want.

4.	Leave the rest of the options unchecked, and the Compression Method as “Default”.

### Building

5.	Click Build and Run, select a folder for the Build (or create one), and click “Select Folder”

6.	It should take 2-3 minutes to finish the build, and another 2 or so minutes to start up the application once the build is completed. It will say “Running” during this time, but it will take time for the old version of the app to be deleted and the new version to be installed, so you won’t immediately see the app run.