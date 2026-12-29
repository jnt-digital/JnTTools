# JnTTools

<p>
  <img src="assets/banner.png" alt="JnT Digital. Tools for Opcenter Execution, for Notepad++, VS Code and Grok Build (formerly Cursor)." width="100%">
</p>

The tools of JnT Digital for people who work with Opcenter Execution, formerly Camstar. They run in the editor that you already use.

| Tool | Helps with | Works in |
|---|---|---|
| [**Camstar Treeview**](#transaction-logs) | Transaction logs | Notepad++, 64-bit |
| [**Opcenter Transaction Log**](#transaction-logs) | Transaction logs | VS Code and Grok Build (formerly Cursor) |
| [**Transaction Log Highlighter**](https://github.com/jnt-digital/Camstar-Opcenter-Transaction-Log-Highlighter) | Colors for transaction logs | Notepad++ |
| [**Opcenter Metadata Tool**](#business-logic-and-metadata), in preparation | Business logic and metadata | VS Code and Grok Build |

## Transaction logs

A transaction log records what a transaction did, line by line. **Camstar Treeview** and **Opcenter Transaction Log** show it as a tree, so you see what ran, in which order, and where it stopped.

<p>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/log-to-tree-dark.png">
    <img src="assets/log-to-tree-light.png" alt="Left, six lines of a log with the depths 1 to 3 and an exception. Right, the same lines as a tree with the exception at the end of its branch." width="100%">
  </picture>
</p>

Both read the same logs and answer the same questions:

| Your question | What helps |
|---|---|
| Where did it fail? | **Tree** shows each exception at the place where it happened |
| Why is it slow? | **Slowest** and **SQL** list the function calls and queries with their times |
| Who set this field? | **Value** follows a field through the transaction |
| Why does it work in one run and not in the other? | **Compare** shows where two logs take another path |
| What was sent to the other system? | **Outbound** lists the messages and where they come from |
| Which log is the right one? | **Folder** lists all logs of a folder with user, object and first error |

The extension for VS Code and Grok Build also colors the log and folds its blocks. For Notepad++, the [Transaction Log Highlighter](https://github.com/jnt-digital/Camstar-Opcenter-Transaction-Log-Highlighter) does this.

## Business logic and metadata

**Opcenter Metadata Tool** is in preparation. It helps you read, write and check CLFs, the business logic of Opcenter Execution. It finds wrong syntax and unknown names while you type, opens the method or query that a CLF calls, and shows which CLFs and queries a change touches. To check names, it needs your Designer database or an export of it.

## Download

The first packages are not here yet. Each one will be in the folder of its tool:

- Camstar Treeview: [camstar-treeview](https://github.com/jnt-digital/JnTTools/tree/main/camstar-treeview)
- Opcenter Transaction Log: [opcenter-log](https://github.com/jnt-digital/JnTTools/tree/main/opcenter-log)

The Transaction Log Highlighter has [its own repository](https://github.com/jnt-digital/Camstar-Opcenter-Transaction-Log-Highlighter), and you can download it now.

## License

You can use each released tool free of charge for 60 days. After that it needs a license file from JNT Digital. The file is free of charge for customers of its services.

To get one, write to [jan.tichy@jnt-digital.net](mailto:jan.tichy@jnt-digital.net). The terms of the released tools are in the [license overview](https://github.com/jnt-digital/JnTTools/blob/main/LICENSE.md).

The Transaction Log Highlighter is not under these terms. It is free under the GNU General Public License, version 3 or any later version, and needs no license file.

## Questions and problems

Write to [jan.tichy@jnt-digital.net](mailto:jan.tichy@jnt-digital.net). Please do not open a GitHub issue, because everyone can read it and a log can hold customer data.

## About JnT Digital

Your Opcenter Execution Partner. More at [www.jnt-digital.net](https://www.jnt-digital.net).

The tools are not products of Siemens. Siemens, Opcenter and Camstar are names of Siemens or its affiliates and only say what the tools work with.
