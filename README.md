# JnTTools

<p>
  <img src="assets/banner.png" alt="JnT Digital. Tools for Opcenter transaction logs, for Notepad++, VS Code and Cursor." width="100%">
</p>

A transaction log of Camstar or Opcenter Execution records what a transaction did, line by line. These tools show it as a tree, so you see what ran, in which order, and where it stopped.

<p>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/log-to-tree-dark.png">
    <img src="assets/log-to-tree-light.png" alt="Left, six lines of a log with the depths 1 to 3 and an exception. Right, the same lines as a tree with the exception at the end of its branch." width="100%">
  </picture>
</p>

## The tools

| Tool | Works in | Folder |
|---|---|---|
| **Camstar Treeview** | Notepad++, 64-bit | [camstar-treeview](https://github.com/jnt-digital/JnTTools/tree/main/camstar-treeview) |
| **Opcenter Transaction Log** | VS Code and Cursor | [opcenter-log](https://github.com/jnt-digital/JnTTools/tree/main/opcenter-log) |

Both read the same logs and answer the same questions:

| Your question | What helps |
|---|---|
| Where did it fail? | **Tree** shows each exception at the place where it happened |
| Why is it slow? | **Slowest** and **SQL** list the function calls and queries with their times |
| Who set this field? | **Value** follows a field through the transaction |
| Why does it work in one run and not in the other? | **Compare** shows where two logs take another path |
| What was sent to the other system? | **Outbound** lists the messages and where they come from |
| Which log is the right one? | **Folder** lists all logs of a folder with user, object and first error |

The extension for VS Code and Cursor also colors the log and folds its blocks.

## Download

The first packages are not here yet. Each one will be in the folder of its tool.

## License

You can use each tool free of charge for 60 days. After that it needs a license file from JNT Digital. The file is free of charge for customers of its services.

To get one, write to [jan.tichy@jnt-digital.net](mailto:jan.tichy@jnt-digital.net). The full terms are in the [license overview](https://github.com/jnt-digital/JnTTools/blob/main/LICENSE.md).

## Questions and problems

Write to [jan.tichy@jnt-digital.net](mailto:jan.tichy@jnt-digital.net). Please do not open a GitHub issue, because everyone can read it and a log can hold customer data.

## About JnT Digital

Your Opcenter Execution Partner. More at [www.jnt-digital.net](https://www.jnt-digital.net).

The tools are not products of Siemens. Siemens, Opcenter and Camstar are names of Siemens or its affiliates and only say what the tools work with.
