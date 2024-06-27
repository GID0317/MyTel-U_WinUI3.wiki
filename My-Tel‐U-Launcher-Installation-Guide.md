# Welcome to the My Tel-U Launcher Installation Guide

This guide will assist you in installing and running the My Tel-U Launcher on your system.

## Table of Contents
1. [Preparation Before Installation](#preparation-before-installation)
2. [Installation Process](#installation-process)
3. [Running the Application](#running-the-application)
## Preparation Before Installation

Before installing MyTel-U, ensure your system meets the following requirements. You can verify this by navigating to `Settings > System`, scrolling down, and selecting `About`. Your Windows specification will be listed under `Device specification`.

![System Requirements](https://github.com/GID0317/MyTel-U_WinUI3/assets/108791227/76bbdaec-f229-40a6-9b81-433aeda7b0fc)

If you're using Windows 10, press `Windows + R`, type `winver`, and press `Enter` to view the winver dialog.

![Winver Dialog](https://github.com/GID0317/MyTel-U_WinUI3/assets/108791227/88c8201a-73ee-41c1-84c3-0f8154677400)

To run a WinUI 3 application, your system must meet the following criteria:

1. **Minimum Windows Version:**
   - Windows 10 (1803+) or Windows 11 (64-bit systems)

2. **Runtime Requirements:**
   - Ensure you have either [.NET 7 or .NET 8 Runtime](https://dotnet.microsoft.com/en-us/download) installed.
   - If not already installed, start the program, and you'll be prompted to download and install it.

Remember to regularly update your Windows version for optimal performance. If you're already using Windows 11 or a version beyond the minimum requirement, you should be able to run the My Tel-U Launcher without any issues.


## Installation Process

To install the My Tel-U Launcher application, navigate to the [Releases](https://github.com/GID0317/MyTel-U_WinUI3/releases) page and select the latest version of the My Tel-U Launcher Application (Recommended).

![Releases Page](https://github.com/GID0317/MyTel-U_WinUI3/assets/108791227/b658f28d-f3a9-4788-925f-b49ea334fe97)

Download the `MyTel_UProto_x.x.x.x_x64.zip` file. Once the download is complete, extract the zip file by right-clicking on it, selecting `Extract All`, and clicking `Extract`.

![Extract Zip](https://github.com/GID0317/MyTel-U_WinUI3/assets/108791227/57011e43-1d78-47f3-a6f1-046b2d7fc433)

This is how it will appear once you have successfully extracted the ZIP file.
![Screenshot 2024-06-23 011023](https://github.com/GID0317/MyTel-U_WinUI3/assets/108791227/671eaef4-96f7-4dac-8d50-a70c8525cd06)

Next, double-click on the `MyTel_UProto_x.x.x.x_x64.cer` file (this allows us to install the MSIX without error). Click `Install`
![image](https://github.com/GID0317/MyTel-U_WinUI3/assets/108791227/05c82132-e415-42e8-9aa1-acb0580f4926)

select `Local Machine` on the store location, and press `Next`. When the UAC dialog appears, select `Yes`. 
![image](https://github.com/GID0317/MyTel-U_WinUI3/assets/108791227/b98a2dd5-6297-4900-bf5c-3b32e31f0452)

Click `Browse`, then click `Trusted Root Certification Authorities` and press `OK`. Click `Next` and then `Finish`. 
![image](https://github.com/GID0317/MyTel-U_WinUI3/assets/108791227/6605db4d-8a52-4c66-bad5-65d042edb700)

A message saying `The import was successful` will appear, indicating the completion of the certification step.

![Certification Step](https://github.com/GID0317/MyTel-U_WinUI3/assets/108791227/ad1b4c1f-d828-4d68-b350-cde8786543fe)

Finally, double-click on the `MyTel_UProto_x.x.x.x_x64.msix` file and press `Install`. Once done, you have successfully installed the MyTel-U application on your Windows system. If you encounter an error during installation, it may mean something went wrong in the certification step, so please follow the steps carefully.
![image](https://github.com/GID0317/MyTel-U_WinUI3/assets/108791227/d2200276-2873-4517-97fb-4f9ecef48a1b)

## Running the Application

If you've successfully installed it, it will look like this. You can find it in the Start menu Recommended section or under the `All Apps` section.

![App in Start Menu](https://github.com/GID0317/MyTel-U_WinUI3/assets/108791227/55a1702e-1f58-4b63-9532-ac09228894e5)

![App Screenshot](https://github.com/GID0317/MyTel-U_WinUI3/assets/108791227/4a28e0a9-e01a-4282-a1d7-7611373cf623)

Congratulations \(￣︶￣*\)) You should now have MyTel-U installed and running on your system. If you encounter any issues, please submit a [Bug Report](https://github.com/GID0317/MyTel-U_WinUI3/issues/new/choose)!