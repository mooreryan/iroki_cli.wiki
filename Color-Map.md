<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**

- [Making The Color Map File](#making-the-color-map-file)
  - [File Format](#file-format)
  - [Examples](#examples)
    - [Two Column Color Maps](#two-column-color-maps)
      - [Color labels and branches](#color-labels-and-branches)
      - [Color labels only](#color-labels-only)
      - [Color branches only](#color-branches-only)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

# Making The Color Map File

The color map file is where the magic of Iroki happens! In this tutorial we will explain how to make and use color maps with Iroki.

## File Format

The color map file is a plain text file with two or three tab-separated columns.

Any line in the file that begins with a `#` will be treated as a comment and ignored.

## Examples

Each of the following examples will add color annotations to the following tree:

```
(s1,(s2,(s3,(s4,(s5,(s6,s7))))));
```

The newick file is available for download [here](https://raw.githubusercontent.com/wiki/mooreryan/iroki/files/basic.tre).

### Two Column Color Maps

In its simplest form, the color map has two columns `name` and `color`. The name refers to the label name of a leaf of the tree. The color can be specified as hex codes (e.g., `#00FF00` for green) or as the name of a color. For a complete list of colors available to use in the color map file, see [this](https://github.com/mooreryan/iroki/wiki/Colors) page.

\#Name | Color
-------|------
seq 1  | red
seq 2  | blue

The color map file is available for download [here](https://raw.githubusercontent.com/wiki/mooreryan/iroki/files/basic1.color_map).

In the above color map, the labels and branches of the sequences named "s1" and "s2" would be matched. However, whether label only, branches only, or both labels and branches are colored depends on the command line options passed in to the Iroki program. 

*Note: See [here](https://github.com/mooreryan/iroki/wiki/Command-Line-Options) for more details on all available command line options.*

#### Color labels and branches

To color both labels and branches, use these options

```
--color-branches
--color-taxa-names
```

and tree will look like this. ([download](https://raw.githubusercontent.com/wiki/mooreryan/iroki/files/basic1_labels_and_branches.nex) it)

![basic1.png](https://raw.githubusercontent.com/wiki/mooreryan/iroki/images/basic1_labels_and_branches.nex.png)

#### Color labels only

To color labels only, use these options

```
--color-taxa-names
```

and tree will look like this. ([download](https://raw.githubusercontent.com/wiki/mooreryan/iroki/files/basic1_labels_only.nex) it)

![basic1.png](https://raw.githubusercontent.com/wiki/mooreryan/iroki/images/basic1_labels_only.nex.png)

#### Color branches only

To color branches only, use these options

```
--color-branches
```

and tree will look like this. ([download](https://raw.githubusercontent.com/wiki/mooreryan/iroki/files/basic1_branches_only.nex) it)

![basic1.png](https://raw.githubusercontent.com/wiki/mooreryan/iroki/images/basic1_branches_only.nex.png)

