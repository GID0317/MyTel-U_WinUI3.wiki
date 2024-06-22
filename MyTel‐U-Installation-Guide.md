Sure, I can help you improve your GitHub wiki page. Here's a revised version:

# Welcome to the MyTel-U Installation Guide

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

The minimum version required to run a WinUI 3 application is Windows 10 (1803+). Please ensure your system meets this requirement to successfully run MyTel-U applications. Regularly update your Windows version to the latest version for optimal performance. If you're already using Windows 11 or a version beyond the minimum requirement, you should be able to run the MyTel-U app without any issues.

## Installation Process

To install the MyTel-U application, navigate to the [Releases](https://github.com/GID0317/MyTel-U_WinUI3/releases) page and select the latest version of the MyTel-U Application (Recommended).

![Releases Page](https://github.com/GID0317/MyTel-U_WinUI3/assets/108791227/b658f28d-f3a9-4788-925f-b49ea334fe97)

Download the `MyTel_UProto_x.x.x.x_x64.zip` file. Once the download is complete, extract the zip file by right-clicking on it, selecting `Extract All`, and clicking `Extract`.

![Extract Zip](https://github.com/GID0317/MyTel-U_WinUI3/assets/108791227/57011e43-1d78-47f3-a6f1-046b2d7fc433)

Next, double-click on the `MyTel_UProto_x.x.x.x_x64.cer` file (this allows us to install the MSIX without error). Click `Install`, select `Local Machine` on the store location, and press `Next`. When the UAC dialog appears, select `Yes`. Click `Browse`, then click `Trusted Root Certification Authorities` and press `OK`. Click `Next` and then `Finish`. A message saying `The import was successful` will appear, indicating the completion of the certification step.

![Certification Step](https://github.com/GID0317/MyTel-U_WinUI3/assets/108791227/ad1b4c1f-d828-4d68-b350-cde8786543fe)

Finally, double-click on the `MyTel_UProto_x.x.x.x_x64.msix` file and press `Install`. Once done, you have successfully installed the MyTel-U application on your Windows system. If you encounter an error during installation, it may mean something went wrong in the certification step, so please follow the steps carefully.

## Running the Application

If you've successfully installed it, it will look like this. You can find it in the Start menu Recommended section or under the `All Apps` section.

![App in Start Menu](https://github.com/GID0317/MyTel-U_WinUI3/assets/108791227/55a1702e-1f58-4b63-9532-ac09228894e5)

![App Screenshot](https://github.com/GID0317/MyTel-U_WinUI3/assets/108791227/4a28e0a9-e01a-4282-a1d7-7611373cf623)

Congratulations \(￣︶￣*\)) You should now have MyTel-U installed and running on your system. If you encounter any issues, please submit a [Bug Report](https://github.com/GID0317/MyTel-U_WinUI3/issues/new/choose)!