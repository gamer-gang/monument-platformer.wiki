# Building

**NOTE: If you are running Windows or Linux, you cannot run on an iOS device. macOS is required for iOS development.**

## Prerequisites

Jump to specific OS:

- [Linux](#linux)
- [Windows](#windows)
- [macOS](#macos)

---

### Linux

#### Git

Install Git using your package manager.

Debian/Ubuntu:

```
# apt install git
```

Arch:

```
# pacman -S git
```

Run `git --version` in a terminal window; you should see something similar to this:

```
$ git --version
git version 2.27.0
```

#### Flutter

Install Flutter, following the guide at <https://flutter.dev/docs/get-started/install/linux>.

Run `flutter --version` in a terminal window; you should see something similar to this:

```
$ flutter --version
Flutter 1.20.0-1.0.pre • channel dev • https://github.com/flutter/flutter.git
Framework • revision f73f498da1 (5 days ago) • 2020-06-18 08:23:22 -0700
Engine • revision c0d52b98d1
Tools • Dart 2.9.0 (build 2.9.0-16.0.dev 2b917f5b6a)
```

If you receive an error, make sure the folder you installed Flutter into is on `$PATH` (e.g. `$HOME/.flutter-sdk/bin`).

#### Android Studio

Even if you're not going to use Android Studio to develop, it is an easy way to install and manage the SDKs required by Flutter.

Download Android Studio from <https://developer.android.com/studio> and follow the instructions in <https://developer.android.com/studio/install#linux>. Alternatively, you can install the Android Studio package from your package manager if it exists.

#### Once complete, click [here](#android-sdk) for next steps.

---

### Windows

#### Git

Download and install Git from <https://gitforwindows.org/>.

#### Git Bash

For this guide, terminal commands should be entered into Git Bash, which, after installing Git, should be availible in the start menu.

The window looks something like this:

![](https://i.stack.imgur.com/ik8KY.png)

Some basic commands:

```sh
cd folder # change directory to './folder'
cd .. # move to parent directory
cd ~ # move to C:\Users\<username>

touch file # create a new file named 'file'
rm file # delete 'file'
cat file # print the contents of 'file'

explorer . # open the current folder in Windows Explorer

git clone https://github.com/username/repo.git # clone username's 'repo' repository to the folder 'repo'
git pull # update a local copy of a repository to the latest upstream change
```

#### Flutter

Install Flutter from <https://flutter.dev/docs/get-started/install/windows>.

#### Android Studio

Even if you're not going to use Android Studio to develop, it is an easy way to install and manage the SDKs required by Flutter.

Download and install Android Studio from <https://developer.android.com/studio>, following the guide at <https://developer.android.com/studio/install#windows> if necessary.

#### Once complete, click [here](#android-sdk) for next steps.

---

### macOS

*macOS guide coming soon*

#### iOS Device setup

Connect your iPhone to your Mac using a lightning cable. If prompted, select "Trust" in the "Trust this Computer?" dialog in iOS.

If you want to use the Xcode emulator, make sure Xcode is installed.

#### Once complete, click [here](#code-editor-installation) for next steps.

---

## Android SDK

Lauch Android Studio and navigate to `⚙️ Configure > SDK Manager`.

![](media/android-studio_sdk-manager.png)

Make sure these items are installed:

- Android SDK
- Android SDK Command-line Tools
- Android SDK Build-Tools

### Android Device Setup

Enable USB debugging on your phone. Consult your manufaturer's manual or Google. Then, connect it to your computer. If prompted, select "Allow" in the "Allow USB Debugging?" popup on your device.

If you want to use the AVD emulator, install it (`⚙️ Configure > AVD Manager` from Android Studio start page).

## Code Editor Installation

Install any editor, like Visual Studio Code, Android Studio, or IntelliJ.

If you're using VS Code, install the Dart and Flutter extensions.

If you want to use Android Studio, install the Flutter and Dart plugins (`⚙️ Configure > Plugins` from start page).

## Verifying Installation

Run `flutter doctor -v` and address any issues.

## Building

First, clone this repository using Git.
```
$ git clone https://github.com/gamer-gang/monument-platformer.git
```

`cd` into the directory, install dependencies, and launch.

```
$ cd monument-platformer
$ flutter pub get
$ flutter run
```
