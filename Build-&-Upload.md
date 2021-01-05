If you want to edit the code of the c6021light, possibly to contribute, or even if you just want to update to another software version, you will need a development toolchain installed. This page will walk you through the steps of setting up a development toolchain on your machine. The walkthrough is intended for beginners. If you are an advances user, you might find certain interesting breadcrumbs in here but can generally feel free to power-use the tools mentioned.

In this walkthrough, we will cover how to install the PlatformIO IDE, how to obtain the source code of c6021light, how to set up PlatformIO to work with the downloaded source code and how to upload source code from PlatformIO to the c6021light.

# Setting up the development environment: PlatformIO IDE

In general, the repository of c6021light is set up to be edited, compiled and uploaded with [PlatformIO](https://platformio.org/). PlatformIO is available cross-platform on Windows, Linux and Mac OS and takes care of installing all additional software required for compiling the code and uploading it to the c6021light on its own. To make use easier, PlatformIO provides the [PlatformIO IDE](https://platformio.org/platformio-ide). The PlatformIO has its own [Installation Manual](https://platformio.org/install/ide?install=vscode) that is easy to follow: [see here](https://platformio.org/install/ide?install=vscode).

# Downloading the Source Code

There are two general ways to obtain a copy of the source code: Downloading a ZIP file of a specific version of the source code or getting the source code via Git. For beginners, we recommend to use the ZIP download. However, we will also briefly mention the steps needed to obtain a copy using Git.

## Downloading the Source Code as a ZIP archive

GitHub offers a variety of ways to get a ZIP archive of the code. You can download a specific release version, the latest and greatest development version, or a specific development version. We will show you all three options in the following.

### Downloading a Release Version

Most people will be interested in downloading newer release versions of the source code. In this case, ZIP archives of the source code for every release are available from the [Releases Page](https://github.com/deltaphi/c6021light/releases). Clicking any Download link will download a file named `vX.Y.zip`to your harddisk, where `X.Y` denotes the version number of the software release, e.g., `v1.4.zip`.

### Downloading the latest Development Version

If you want to get a specific non-release version of the code or even the latest state of development, you can download it from the [Code Page](https://github.com/deltaphi/c6021light). Simply click on the green "Code" button in the top right and select "Download ZIP". This will download  a file named `master.zip` to your harddisk. While this file is perfectly useable, note that it contains no information about what version of the software you just downloaded. This is an issue if you ask for support, as noone will be able to reproduce your exact setup. A better approach is to download a specific Development Version.

### Downloading a specific Development Version

When you first visit the [Code Page](https://github.com/deltaphi/c6021light), it shows you the contents of the latest commit to the master branch. To download an archive of a specific version (especially specifically this latest development version), first click on the Commit Hash slightly below the green "Code" button. This will take you to a view of the changes made in that specific commit. Next, go to the overview of the project files for this specific commit by clicking the "Browse Files" button (located roughly where the "Code" button was on the previous page). Now click on the green "Code" button and select "Download Zip". Note that this will download a file with a cryptic name to your harddisk, e.g., `469f289820df5fd4852d942dc2a3e9cc254723f6.zip`. This cryptig name is the *Git Commit Hash* that uniquely identifies the version of the software you just downloaded to everyone else. If you need help with a non-release version, make sure to have this commit hash available.

## Downloading the Source Code using Git

You first need to install Git on your machine. On Linux, Git an be obtained from the packet manager of your distribution. On Mac OS, use a custom package manager yuch as homebrew. On Windows, installation Packages are available from [Git for Windows](https://gitforwindows.org/).

Once you have git set up, you can clone any git repository to your harddrive by following the [Instructions provided by GitHub](https://docs.github.com/en/free-pro-team@latest/github/creating-cloning-and-archiving-repositories/cloning-a-repository).

# Load the Source Code into the PlatformIO IDE

TBD: Open the folder that directly contains the platformio.ini

## Verifying the Setup

TBD: Build the Software locally and verify that the compile succeeds.

# Building and Uploading the Source Code

## Upload using Serial

TBD

## Upload using ST-Link V2 Debugger

TBD