<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**

- [Making The Color Map File](#making-the-color-map-file)
  - [File Format](#file-format)
  - [Default Color](#default-color)
  - [Two Column Color Maps](#two-column-color-maps)
    - [Color labels and branches](#color-labels-and-branches)
    - [Color labels only](#color-labels-only)
    - [Color branches only](#color-branches-only)
  - [Three Column Color Maps](#three-column-color-maps)
    - [Command line coloring options with three colomn color maps](#command-line-coloring-options-with-three-colomn-color-maps)
    - [A simple example](#a-simple-example)
      - [Color labels and branches](#color-labels-and-branches-1)
      - [Color labels only](#color-labels-only-1)
      - [Color branches only](#color-branches-only-1)
    - [Without Tags](#without-tags)
      - [Color labels and branches](#color-labels-and-branches-2)
      - [Color labels only](#color-labels-only-2)
      - [Color branches only](#color-branches-only-2)
    - [With Tags](#with-tags)
      - [Color labels and branches](#color-labels-and-branches-3)
      - [Color labels only](#color-labels-only-3)
      - [Color branches only](#color-branches-only-3)
    - [Some with tags, some without tags](#some-with-tags-some-without-tags)
      - [Color labels and branches](#color-labels-and-branches-4)
      - [Color labels only](#color-labels-only-4)
      - [Color branches only](#color-branches-only-4)
    - [Valid but redundant](#valid-but-redundant)
    - [Invalid color map](#invalid-color-map)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

# Making The Color Map File

The color map file is where the magic of Iroki happens! In this tutorial we will explain how to make and use color maps with Iroki.

## File Format

- The color map file is a plain text file with two or three tab-separated columns.
- Any line in the file that begins with a `#` will be treated as a comment and ignored.
- Color names and hex codes are case insensitive.
- Hex codes must begin with a `#`.

## Default Color

The default color is `black`. 

This has a few implications.

- If a cell in the color map is empty or missing, Iroki will assume that you want that item to be black. If you want to be more explicit, you can but `black` in any blank cell in the following examples.
- If there are sequences in the tree that are NOT in the color map file, these sequences will also remain black.

## Two Column Color Maps

Each of the examples for the two column color map will add color annotations to the following tree:

```
(s1,(s2,(s3,(s4,(s5,(s6,s7))))));
```

The newick file is available for download [here](https://raw.githubusercontent.com/wiki/mooreryan/iroki/files/basic.tre).

In its simplest form, the color map has two columns `name` and `color`. The name refers to the label name of a leaf of the tree. The color can be specified as hex codes (e.g., `#00FF00` for green) or as the name of a color. For a complete list of colors available to use in the color map file, see [this](https://github.com/mooreryan/iroki/wiki/Colors) page.

\#Name | Color
-------|------
s1     | red
s2     | blue

The color map file is available for download [here](https://raw.githubusercontent.com/wiki/mooreryan/iroki/files/basic1.color_map).

In the above color map, the labels and branches of the sequences named "s1" and "s2" would be matched. However, whether label only, branches only, or both labels and branches are colored depends on the command line options passed in to the Iroki program. 

*Note: See [here](https://github.com/mooreryan/iroki/wiki/Command-Line-Options) for more details on all available command line options.*

### Color labels and branches

To color both labels and branches, use these options

```
--color-branches
--color-taxa-names
```

and tree will look like this. ([download](https://raw.githubusercontent.com/wiki/mooreryan/iroki/files/basic1_labels_and_branches.nex) it)

![basic1.png](https://raw.githubusercontent.com/wiki/mooreryan/iroki/images/basic1_labels_and_branches.nex.png)

### Color labels only

To color labels only, use these options

```
--color-taxa-names
```

and tree will look like this. ([download](https://raw.githubusercontent.com/wiki/mooreryan/iroki/files/basic1_labels_only.nex) it)

![basic1.png](https://raw.githubusercontent.com/wiki/mooreryan/iroki/images/basic1_labels_only.nex.png)

### Color branches only

To color branches only, use these options

```
--color-branches
```

and tree will look like this. ([download](https://raw.githubusercontent.com/wiki/mooreryan/iroki/files/basic1_branches_only.nex) it)

![basic1.png](https://raw.githubusercontent.com/wiki/mooreryan/iroki/images/basic1_branches_only.nex.png)

## Three Column Color Maps

The three column color map is used when you want to color labels and branches separately.

The three column color map has the following columns: `name`, `label color`, and `branch color`. 

The following examples will all use the following Newick file.

```
(s1,(s2,(s3,(s4,(s5,(s6,(s7,s8)))))));
```

You can download the file [here](https://raw.githubusercontent.com/wiki/mooreryan/iroki/files/three_column_color_map.newick).

### Command line coloring options with three colomn color maps

As in the two column color maps, we can specify whether to color labels, branches, or both at the command line. These options have a higher precedence than the color map itself. This means that the command line coloring options will override anything that is in the color map file. For example, if `s1` is specified to have its label colored blue, and its branch colored red, but only the `--color-branches` option is passid to Iroki, any color specifications for labels in the color map will be ignored. The examples that follow will help illustrate this behavior.

### A simple example

\#Name | Label Color | Branch Color
-------|-------------|-------------
s1     | red         | green
s2     | blue        | red

In this example, the label of `s1` will be red while the branch will be green. Similarly, the label for `s2` will be blue and the branch will be red.

#### Color labels and branches

Command line options: `--color-branches --color-taxa-names`.

![A simple example tree](https://raw.githubusercontent.com/wiki/mooreryan/iroki/images/a_simple_example.nexus.png)

#### Color labels only

Command line options: `--color-taxa-names`.

![A simple example -- labels only](https://raw.githubusercontent.com/wiki/mooreryan/iroki/images/a_simple_example.labels_only.nexus.png)

#### Color branches only

Command line options: `--color-branches`.

![A simple example -- branch only](https://raw.githubusercontent.com/wiki/mooreryan/iroki/images/a_simple_example.branches_only.nexus.png)

The last example was a simple one, but the color map is actually pretty flexible in the different ways that you can specify colors. Let's take a look.

### Without Tags

Iroki will infer whether you want the label or the branch to be colored based on the column.

\#Name | Label Color | Branch Color
-------|-------------|-------------
s1     | blue        | red
s2     | red         | blue
s3     | blue        |
s4     | red         |
s5     |             | red
s6     |             | blue

#### Color labels and branches

Command line options: `--color-branches --color-taxa-names`.

![Tree without tags](https://raw.githubusercontent.com/wiki/mooreryan/iroki/images/without_tags.nexus.png)

#### Color labels only

Command line options: `--color-taxa-names`.

![Tree without tags -- labels only](https://raw.githubusercontent.com/wiki/mooreryan/iroki/images/without_tags.labels_only.nexus.png)

#### Color branches only

Command line options: `--color-branches`.

![Tree without tags -- branches only](https://raw.githubusercontent.com/wiki/mooreryan/iroki/images/without_tags.branches_only.nexus.png)

### With Tags

Sometimes it is better to be explicit about what you are doing. Therefore you can use tags you can use tags to clarify things.

Regardless of the column that a color specification is in, if it has a tag, Iroki will use the tag to infer whether to color the label or the branch.

The following are all valid tags:

- `label:red`
- `label:#ff0000`
- `branch:red`
- `branch:#ff0000`

Here is an example of using tags.

\#Name | Label Color   | Branch Color
-------|---------------|-------------
s1     | label:blue    | branch:red
s2     | label:red     | branch:blue
s3     | branch:blue   | label:red
s4     | branch:red    | label:blue
s5     | label:blue    |
s6     | label:red     |
s7     |               | branch:red
s8     |               | branch:blue


#### Color labels and branches

Command line options: `--color-branches --color-taxa-names`.

![Tree with tags](https://raw.githubusercontent.com/wiki/mooreryan/iroki/images/with_tags.nexus.png)

#### Color labels only

Command line options: `--color-taxa-names`.

![Tree with tags -- labels only](https://raw.githubusercontent.com/wiki/mooreryan/iroki/images/with_tags.labels_only.nexus.png)

#### Color branches only

Command line options: `--color-branches`.

![Tree with tags -- labels only](https://raw.githubusercontent.com/wiki/mooreryan/iroki/images/with_tags.branches_only.nexus.png)

### Some with tags, some without tags

You can mix specifying colors with tags and without tags, and Iroki will know what to do.

\#Name | Label Color   | Branch Color
-------|---------------|-------------
s1     | label:blue    | red
s2     | label:red     | blue
s3     | blue          | branch:red
s4     | red           | branch:blue

#### Color labels and branches

Command line options: `--color-branches --color-taxa-names`.

![Tree -- some with tags, some without](https://raw.githubusercontent.com/wiki/mooreryan/iroki/images/some_with_tags_some_without.nexus.png)

#### Color labels only

Command line options: `--color-taxa-names`.

![Tree -- some with tags, some without -- labels only](https://raw.githubusercontent.com/wiki/mooreryan/iroki/images/some_with_tags_some_without.labels_only.nexus.png)

#### Color branches only

Command line options: `--color-branches`.

![Tree -- some with tags, some without -- labels only](https://raw.githubusercontent.com/wiki/mooreryan/iroki/images/some_with_tags_some_without.branches_only.nexus.png)

### Valid but redundant

This color map is valid, but each row has redundant color specification.

\#Name | Label Color   | Branch Color
-------|---------------|-------------
s1     | blue          | label:blue
s2     | branch:blue   | blue
s3     | label:blue    | label:blue
s4     | branch:blue   | branch:blue

### Invalid color map

This color map has rows which are all invalid because of ambiuguous color specification.

\#Name | Label Color   | Branch Color
-------|---------------|-------------
s1     | blue          | label:red
s2     | label:blue    | label:red
s3     | branch:blue   | red
s4     | branch:blue   | branch:red
s5     |               | label:blue
s6     | branch:blue   |

Here are the reasons why each row is invalid...

- `s1` and `s2` specify both `blue` and `red` for label color
- `s3` and `s4` specify both `blue` and `red` for branch color
- `s5` specifies both `blue` and `black` for label color
- `s6` specifies both `blue` and `black` for branch color

Iroki will raise an error if your color map has any of the above ambiguities.



