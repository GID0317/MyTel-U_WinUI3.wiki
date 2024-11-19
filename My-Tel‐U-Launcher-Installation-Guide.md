# Welcome to the My Tel-U Launcher Installation Guide

This guide will assist you in installing and running the My Tel-U Launcher on your system.

## Table of Contents
1. [Preparation Before Installation](#preparation-before-installation)
2. [Installation Process](#installation-process)
3. [Running the Application](#running-the-application)
## Preparation Before Installation

Before installing MyTel-U, ensure your system meets the following requirements. You can verify this by navigating to `Settings > System`, scrolling down, and selecting `About`. Your Windows specification will be listed under `Device specification`.

<div style="display: flex; align-items: center;">
    <img src="https://github.com/user-attachments/assets/a65db1be-9213-4229-a8ea-1ec06fb840be" alt="image" width="170"/>
    <img src="https://github.com/user-attachments/assets/c2add3c1-b3e1-4209-ada2-772e49661699" alt="System Requirements" width="700"/>
</div>

If you're using Windows 10, press `Windows + R`, type `winver`, and press `Enter` to view the winver dialog.

<div style="display: flex; align-items: center;">
    <img src="https://github.com/user-attachments/assets/e5bf5ea0-6ad4-4685-99f5-e920747616cd" alt="image" width="590"/>
    <img src="https://github.com/GID0317/MyTel-U_WinUI3/assets/108791227/88c8201a-73ee-41c1-84c3-0f8154677400" alt="System Requirements" width="280"/>
</div>

To run a WinUI 3 application, your system must meet the following criteria:

1. **Minimum Windows Version:**
   - Windows 10 (1803+) or Windows 11 (64-bit systems)

2. **Runtime Requirements:**
   - Ensure you have either [.NET 7 Runtime or .NET 8 Runtime](https://dotnet.microsoft.com/en-us/download) installed.
   - If not already installed, start the program, and you'll be prompted to download and install it.

Remember to regularly update your Windows version for optimal performance. If you're already using Windows 11 or a version beyond the minimum requirement, you should be able to run the My Tel-U Launcher without any issues.


## Installation Process

To install the My Tel-U Launcher application, navigate to the [Releases](https://github.com/GID0317/MyTel-U_WinUI3/releases) page and select the latest version of the My Tel-U Launcher Application (Recommended).

![Releases Page](https://github.com/GID0317/MyTel-U_WinUI3/assets/108791227/b658f28d-f3a9-4788-925f-b49ea334fe97)

Download the `MyTel_UProto_x.x.x.x_x64.zip` file. Once the download is complete, extract the zip file by right-clicking on it, selecting `Extract All`, and clicking `Extract`. This is how it will appear once you have successfully extracted the ZIP file.

<div style="display: flex; align-items: center;">
    <img src="https://github.com/GID0317/MyTel-U_WinUI3/assets/108791227/57011e43-1d78-47f3-a6f1-046b2d7fc433" alt="image" width="300"/>
<img src="https://github.com/GID0317/MyTel-U_WinUI3/assets/108791227/671eaef4-96f7-4dac-8d50-a70c8525cd06" alt="image" width="700"/>
</div>

Next, double-click on the `MyTel_UProto_x.x.x.x_x64.cer` file (this allows us to install the MSIX without error). Click `Install`, Then select `Local Machine` on the store location, and press `Next`. When the UAC dialog appears, select `Yes`.

<div style="display: flex; align-items: center;">
    <img src="https://github.com/user-attachments/assets/7bb38094-2e88-492b-aa55-d782f7a71d0a" alt="image" width="400"/>
    <img src="https://github.com/user-attachments/assets/321086fa-e139-4a63-8ff3-0e37409d1c09" alt="System Requirements" width="500"/>
</div>

Click `Browse`, then click `Trusted Root Certification Authorities` and press `OK`. Click `Next` and then `Finish`. 

<div style="display: flex; align-items: center;">
    <img src="https://github.com/user-attachments/assets/ccd8b58c-9b85-4c0e-84c0-137ff8224d2b" alt="image" width="400"/>
    <img src="https://github.com/user-attachments/assets/25f67cdc-bf94-429e-89a8-b25e246c26a4" alt="System Requirements" width="400"/>
</div>
A message saying `The import was successful` will appear, indicating the completion of the certification step.

![Certification Step](https://github.com/GID0317/MyTel-U_WinUI3/assets/108791227/ad1b4c1f-d828-4d68-b350-cde8786543fe)

Finally, double-click on the `MyTel_UProto_x.x.x.x_x64.msix` file and press `Install`. Once done, you have successfully installed the MyTel-U application on your Windows system. If you encounter an error during installation, it may mean something went wrong in the certification step, so please follow the steps carefully.

<img src="https://github.com/GID0317/MyTel-U_WinUI3/assets/108791227/d2200276-2873-4517-97fb-4f9ecef48a1b" alt="image" width="500"/>

## Running the Application

If you've successfully installed it, it will look like this. You can find it in the Start menu Recommended section or under the `All Apps` section.

![App in Start Menu](https://github.com/GID0317/MyTel-U_WinUI3/assets/108791227/55a1702e-1f58-4b63-9532-ac09228894e5)

![App Screenshot](https://github.com/GID0317/MyTel-U_WinUI3/assets/108791227/4a28e0a9-e01a-4282-a1d7-7611373cf623)

Congratulations \(￣︶￣*\)) You should now have MyTel-U installed and running on your system. If you encounter any issues, please submit a [Bug Report](https://github.com/GID0317/MyTel-U_WinUI3/issues/new/choose)!