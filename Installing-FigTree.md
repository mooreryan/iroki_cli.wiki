<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**

- [Installing FigTree](#installing-figtree)
  - [Prerequisites](#prerequisites)
  - [Mac](#mac)
  - [Linux](#linux)
  - [Windows](#windows)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

# Installing FigTree

Though the Nexus file format output by Iroki is viewable by a variety of tree viewers, the color annotations that Iroki adds are only readable by [FigTree](http://tree.bio.ed.ac.uk/software/figtree/). In this tutorial, we will show you how to install FigTree.

## Prerequisites

The Mac dmg version requires Java 1.6 or higher which is available on OS X Snow Leopard (10.6) or above.

The Java executable version, which can be used on Mac and Linux (and maybe Windows?), requires Java 1.5 or higher.

## Mac

*Note: The dmg version requires Java 1.6 or higher which is available on OS X Snow Leopard (10.6) or above.*

First, download the dmg from the FigTree website [here](http://tree.bio.ed.ac.uk/download.html?name=figtree&id=90&num=1).

Next, open up the dmg. You should see something like this:

![FigTree dmg contents](https://raw.githubusercontent.com/wiki/mooreryan/iroki/images/figtree_dmg.png)

To install the software, drag the `FigTree v1.4.2` icon to the Applications folder on your Mac.

![Drag FigTree to Applications](https://raw.githubusercontent.com/wiki/mooreryan/iroki/images/drag_figtree_to_apps.png)

After it is done copying, FigTree will be installed on your Mac and you can eject the dmg.

![Eject the FigTree dmg](https://raw.githubusercontent.com/wiki/mooreryan/iroki/images/eject_figtree_dmg.png)

## Linux

*Note: This will work on Mac OS X as well.*

Download the Java executable jar from the FigTree website [here](http://tree.bio.ed.ac.uk/download.html?name=figtree&id=90&num=3). Assuming that the archive was downloaded to `~/Downloads`, the following command will unzip and untar the archive.

```
tar xzf ~/Downloads/FigTree_v1.4.2.tgz
```

Change the file to be executable.

```
chmod 755 ~/Downloads/FigTree_v1.4.2/bin/figtree
```

Now, FigTree can be started using the following command.

```
~/Downloads/FigTree_v1.4.2/bin/figtree
```

If you want, you can move this executable to somewhere on your path, e.g., `/usr/local/bin` so that you can run FigTree without specifying the whole path every time. Note that this operation may require `sudo` privileges.

```
cp bin/figtree /usr/local/bin
```

Now we can use the command

```
figtree
```

to start the program.

## Windows

A windows executable can be found [here](http://tree.bio.ed.ac.uk/download.html?name=figtree&id=90&num=2).