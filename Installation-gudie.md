# Git
## 1.0 Install Git
### 1.1 MacOS and Linux
Git is preinstalled on many Linux-distributions and MacOS sometimes have Git preinstalled. Write `git --version` in the terminal to verify that Git is installed. If Git was not installed, you should now get instructions in the terminal about how to install Git. Your Mac might ask you to install the *Xcode Command Line Tools* – do this, these tools contains Git.

### 1.2 Windows
Windows does not have Git preinstalled. There are two alternatives to install Git in Windows:
- Git for Windows: Download and install *Git for Windows* https://gitforwindows.org. This is a terminal that contains all the Git functionality.
- Windows 10 Linux Subsystem: If you use Windows 10 you can install a Linux terminal in Windows that works just like a normal Linux terminal with all its features. This means that you can run Git, SSH, Docker etcetera from it. Search for Windows 10 Linux Subsystem for installation instructions.

## 2.0 Get started
When you have installed Git you need to download the Pumba development git repository. In the terminal, go to the folder you want to download the project in. You could call this folder *repos* for example and clone the repository into that folder. Clone the repository with the following command: `git clone https://github.com/pumpumba/project_TBD.git`.

The first time you use Git it might ask you to set some information such as your name etcetera. You will also have to connect to Github via SSH if you want to be able to push to the repository, here is a guide: https://help.github.com/articles/connecting-to-github-with-ssh/

If you use the Windows 10 Linux Subsystem, make sure that you stand in a folder that is accessible by Windows.

This is what it could look like after getting started:
[Getting started MacOS](https://raw.githubusercontent.com/pumpumba/Influsion-back-end/master/readme_files/Gettingstartedmac.png)
[Getting started MacOS](https://github.com/pumpumba/Influsion-back-end/tree/master/readme_files)

# Docker

## Installation of Docker

Start by downloading Docker Desktop:

* [Windows 10 Professional or Enterprise 64-bit](https://store.docker.com/editions/community/docker-ce-desktop-windows)

* [Mac OS Yosemite 10.10.3 or above](https://store.docker.com/editions/community/docker-ce-desktop-mac)

* [Docker Toolbox for other Windows or OSX versions](https://docs.docker.com/toolbox/overview/)

* [Other operating systems](https://store.docker.com/search?type=edition&offering=community)

Make sure to choose a linux container environment during installation (standard). After installation you are good to go.

## Using Docker

1. Start a terminal on your computer. If you are using Docker Toolbox, start the docker terminal included in the installation.
2. Navigate to your project folder (Example: /Projects/Influsion). Make sure you have cloned the project from Git.
3. To run the server, enter `docker-compose up --build`. This will build the container and then run it in the foreground of the terminal. You can add the command `-d` which runs it detached so you can continue using the terminal for other use.
4. Navigate to [localhost](http://localhost) if you are using Docker Desktop. If you are using Docker toolbox your host IP will probably differ, but will be specified when starting the server.

# Live URLs
* [Link to front-end client](http://13.93.37.179/)
* [Link to back-end server](http://40.127.101.155/)