## Installation

The SysSon software is a cross-platform tool released under the GNU GPL v3+ open source license. Its installation is straight forward.

### Preconditions

#### Java Development Kit (JDK)

SysSon is developed in the [Scala programming language](http://scala-lang.org/). Scala runs on the Java virtual machine, and you must ensure that you have Java 6 or higher installed (we run SysSon on OpenJDK 6 and 7 as well as Apple/Oracle JDK 6; it has not been thoroughly tested on Java 8, yet).

- on OS X, you should already have an appropriate Java installation
- on Windows, you may need to [install Java](https://www.java.com/en/download/help/windows_manual_download.xml).
- on Linux, you may need to install Java using your default package manager. For example, on Debian, a `sudo apt-get install openjdk-7-jdk` will do.

You can verify the Java version by opening a shell/terminal and execute

    java -version

(Note that Java 6 technically is Java 1.6, and Java 7 has a version identifier 1.7).

#### SuperCollider

For the real-time sound synthesis, ScalaCollider uses the SuperCollider server. See the [official website](http://supercollider.sf.net/) for download and installation instruction. We recommend SuperCollider 3.6.0 or newer.

__Note OS X Users:__ We have seen various problems with SuperCollider 3.6.6, especially on Snow Leopard (OS X 10.6). We highly recommend using 3.6.5 instead.

### Building from Source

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

### Getting a Binary

We also provide a readily compiled binary for all platforms at the [GitHub Releases Page](https://github.com/iem-projects/sysson/releases/tag/v0.9.0). After downloading and un-zipping, you find the executable jar file `SysSon.jar`, a launcher script `SysSon.command` or an OS X application `SysSon.app`.

### Running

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