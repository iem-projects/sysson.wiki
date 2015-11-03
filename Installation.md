# Installation

This document describes how to install the SysSon software on a new computer. SysSon depends on a prior installation of Java and SuperCollider. This is explained in the section [Preconditions](#Preconditions). SysSon itself may then be either obtained as an already compiled [Binary](#Getting a Binary) (a simple process) or compiled from [Source Code](#Building from Source) (a more involved process). After the installation, you can learn how to [Run](#Running) the application.

## Preconditions

### Java Development Kit (JDK)

SysSon requires alternatively a Java runtime (JRE) or a full Java development kit (JDK). The supported Java version is 6 or higher. We have tested SysSon with OpenJDK 6, Apple JDK 6, OpenJDK 7 and Oracle JDK 8.

#### Determining Existing Version

To verify if an appropriate Java is installed, open a shell/terminal (OS X: `/Applications/Utilities/Terminal.app`, Windows: `cmd.exe`) and execute:

    java -version

If the shell replies `java: command not found`, there is not existing Java version, proceed to the download before. OS X may detect that you try to run Java although it is not yet installed and offer you directly to proceed to the installation. If Java is installed, you will read something like the following:

    java version "1.8.0_66"
    Java(TM) SE Runtime Environment (build 1.8.0_66-b17)
    Java HotSpot(TM) 64-Bit Server VM (build 25.66-b17, mixed mode)

If you have trouble, you may want to consult this page: http://www.wikihow.com/Determine-Java-Version

The installation process depends on your operating system. The easiest way is through the official [Oracle Java Download](https://www.java.com/en/download/) site that offers downloads for Linux, Windows and OS X. On Linux, you may want to choose OpenJDK instead which is open source. For example, on Debian, a `sudo apt-get install openjdk-8-jdk` will do. On older Debian versions, you may need to use `openjdk-7-jdk` instead.

(Note that Java 6 technically is Java 1.6, Java 7 is 1.7, and Java 8 is 1.8).

### SuperCollider

SuperCollider is a sound synthesis server used by SysSon. The official website is https://supercollider.github.io/. Here you can find download and installation instruction.

**VERY IMPORTANT:** As of this writing, the latest released version is 3.6.6 which is **defect** as multi-channel file streaming does not work which SysSon relies on. If you have this version, please remove it! You must install version an older 3.6.x version. Pre-releases of the upcoming version 3.7 may be available, but these have not been tested with SysSon yet, so we cannot recommend their installation at this point.

#### OS X

Follow the direct link to "3.6.5 installer (old Cocoa IDE)"

#### Linux

Ubuntu and Debian: Do not install the default package which as of this writing is the broken 3.6.6. You can list the available versions from the shell like this:

    apt-cache showpkg supercollider

For example, on Debian you may find `1:3.6.6~repack-2-1` and `1:3.6.3~repack-7`. Make sure you use 3.6.3 in this case. On Ubuntu the package is probably called `1:3.6.3-0ubuntu1~oneiric1`. Then to install the correct version:

    sudo apt-get install supercollider=1:3.6.3~repack-7

(or the appropriate version string for 3.6.5 or older on Ubuntu). If you prefer a graphical tool, here is tutorial for Ubuntu: http://www.howtogeek.com/117929/how-to-downgrade-packages-on-ubuntu/

You may then also want to inhibit automatic updates of SuperCollider which would proceed to the broken 3.6.6:

    sudo apt-mark hold supercollider

#### Windows

There is not direct link on the SuperCollider website. Please go directly to http://sourceforge.net/projects/supercollider/files/Windows/3.6/ and download version 3.6.5.

## Getting a Binary

We provide a readily compiled binary for all platforms at the [GitHub Releases Page](https://github.com/iem-projects/sysson/releases/tag/v0.9.0). After downloading and un-zipping, you find the executable jar file `SysSon.jar`, a launcher script `SysSon.command` or an OS X application `SysSon.app`.

## Building from Source

Building SysSon from source is simple: just clone the repository and run the sbt build tool. It will download all necessary dependencies, including Scala itself.

The best way to get the source code, is via the git source code management tool. The [official website](http://git-scm.com/) has download links for all major platforms. Once you have git up and running, open a shell/terminal and decide for a directory in which you want SysSon to be installed

    cd <some-base-directory>

Now clone the repository

    git clone git@github.com:iem-projects/sysson.git

If you are having trouble with your firewall, try the https variant:

    git clone https://github.com/iem-projects/sysson.git

This will download the sources into a new directory `sysson`. Change into that directory:

    cd sysson

It includes a shell script `sbt` that works out-of-the-box on Linux and Mac. It probably does _not_ work on Windows. In any case, you can follow the installation instructions for sbt from [the official website](http://www.scala-sbt.org/release/tutorial/Setup.html). Once sbt is up and running, you can build the software:

    ./sbt assembly

If you do not want to use the sbt shell script (e.g. on Windows) and you have installed sbt on your system, use instead

    sbt assembly

The first time you run this, it will take a while, because the only bit on your computer initially is the sbt launcher. The launcher will download and install the full sbt build-tool, then the Scala compiler and Scala library, followed by the libraries on which SysSon depends, and finally it will start compiling SysSon.

When sbt successfully finishes, you have a self-contained executable jar file `SysSon.jar` in your installation directory.

On __OS X__, alternatively an application bundle can be created via

    ./sbt appbundle

(This requires that you have developer tools installed. If it doesn't work, fall back to the `assembly` task).

## Running

From a shell, you can run the application like this:

    java -Xmx1024m -jar SysSon.jar

These settings are fine for Java 7. If your system defaults __Java 6__ (mostly OS X), you __must increase the memory settings__. The following is probably an overkill but has proven to work flawlessly:

    java -Xms2048m -Xmx2048m -XX:PermSize=256m -XX:MaxPermSize=512m -server -jar SysSon.jar

Starting from a desktop depends on the platform:

__On Linux__, have a look at `SysSon.desktop` for a clickable dock icon. For standard desktop managers such as GNOME or KDE, you can simply copy that file:

    cp SysSon.desktop ~/.local/share/applications/

...and then edit it using your favourite editor, such as vim:

    vi ~/.local/share/applications/SysSon.desktop

Adjust the paths in the lines starting with `Exec` and `Icon` to reflect the actual installation location on your computer. You should then be able to add SysSon to your desktop manager's dock.

__On OS X__, you can use the application bundle `SysSon.app` if provided.