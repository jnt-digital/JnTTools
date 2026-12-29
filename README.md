# JnTTools

<p>
  <img src="assets/banner.png" alt="JnT Digital. Tools for Opcenter Execution, for Notepad++ and VS Code." width="100%">
</p>

The tools of JnT Digital for people who work with Opcenter Execution, formerly Camstar. They run in the editor that you already use.

| Tool | Helps with | Works in |
|---|---|---|
| [**Camstar Treeview**](#transaction-logs) | Transaction logs | Notepad++, 64-bit |
| [**Opcenter Transaction Log**](#transaction-logs) | Transaction logs | VS Code |
| [**Transaction Log Highlighter**](https://github.com/jnt-digital/Camstar-Opcenter-Transaction-Log-Highlighter) | Colors for transaction logs | Notepad++ |
| [**Business Rule Highlighter**](https://github.com/jnt-digital/Camstar-Opcenter-Business-Rule-Highlighter) | Colors for CLFs | Notepad++ |
| [**Opcenter Metadata Tool**](#business-logic-and-metadata), in preparation | Business logic and metadata | VS Code |

## Transaction logs

A transaction log records what a transaction did, line by line. **Camstar Treeview** and **Opcenter Transaction Log** show it as a tree, so you see what ran, in which order, and where it stopped.

<p>
  <img src="assets/vscode-tree.png" alt="Opcenter Transaction Log in VS Code. On the left the tree, with the exception under dmoStopLot. On the right the log, at the line of the exception." width="100%">
</p>

**Opcenter Transaction Log** in VS Code. The tree is on the left, the log is beside it.

Both tools read the same logs and have the same views. The pictures come from both of them. They show a demo log with invented data.

### Where did it fail?

**Tree** shows each exception at the place where it happened. *Only errors* hides the rest, so the path to the exception stays.

<p>
  <img src="assets/notepad-only-errors.png" alt="Camstar Treeview with the option Only errors. The path goes from dmoFinishLot over BeforeExecute and dmoCheckYield to dmoStopLot, where the exception stands." width="640">
</p>

### Did my method run?

**Search** shows only the blocks with this name and the way to them.

<p>
  <img src="assets/notepad-search.png" alt="Camstar Treeview with a search for dmoCheckYield. One block is left in the tree, with the blocks that lead to it." width="640">
</p>

### Why is it slow?

**Slowest** lists the function calls with their times. Here one query took 1,842 ms, the next one 17 ms.

<p>
  <img src="assets/notepad-slowest.png" alt="The view Slowest. The first row is a query in dmoCalculateYield with 1,842 ms. The next rows are queries with 17 ms and less." width="640">
</p>

**SQL** lists the queries. *Only repeated* finds queries that ran ten times or more in one transaction.

<p>
  <img src="assets/notepad-repeated-queries.png" alt="The view SQL with the option Only repeated. The query dmoGetPartStock ran 14 times in one transaction, always in the block dmoCheckPart." width="640">
</p>

### Who set this field?

**Value** follows a field through the transaction, also through two logs. Here the field Yield is 71.5 in this log and 96.0 in the good one.

<p>
  <img src="assets/vscode-value.png" alt="The view Value in VS Code for the field Yield. First both logs have 100. Then this log has 71.5 and the good log has 96.0. The log beside it stands at the line that set the value." width="100%">
</p>

### Why does it work in one run and not in the other?

**Compare** shows where two logs take another path, the first place on top.

<p>
  <img src="assets/vscode-compare.png" alt="The view Compare in VS Code with a good log as baseline. Three differences, the first one in the block dmoCheckYield. The log beside it stands at dmoStopLot, just before the exception." width="100%">
</p>

### What was sent to the other system?

**Outbound** lists the messages, with the phase and the service that sent them.

<p>
  <img src="assets/notepad-outbound.png" alt="The view Outbound with one message, CIO MachineState. The phase is BeforeExecute and the service is dmoFinishLot." width="640">
</p>

### Which log is the right one?

**Folder** lists all logs of a folder with user, object and first error.

<p>
  <img src="assets/notepad-folder.png" alt="The view Folder with two logs. Each row has the start time, the transaction, the user, the object and the time in ms." width="640">
</p>

### Which code ran?

*Open CLF* opens the CLF at the line of the function. In VS Code you can also see it inside the log. For this you need the exported CLFs, and you set their folder once.

<p>
  <img src="assets/vscode-clf.png" alt="A log in VS Code. Below the line that sets the field Yield, a small window shows the CLF dmoCalculateYield at the line with the formula." width="100%">
</p>

### And in the log itself

The extension for VS Code also colors the log and folds its blocks. For Notepad++, the [Transaction Log Highlighter](https://github.com/jnt-digital/Camstar-Opcenter-Transaction-Log-Highlighter) does this.

## Business logic and metadata

**Opcenter Metadata Tool** is in preparation. It helps you read, write and check CLFs, the business logic of Opcenter Execution. It finds wrong syntax and unknown names while you type, opens the method or query that a CLF calls, and shows which CLFs and queries a change touches. To check names, it needs your Designer database or an export of it.

A CLF in VS Code, with colors. A bracket is missing, and the tool marks the place:

<p>
  <img src="assets/vscode-clf-check.png" alt="An invented CLF in VS Code with colored keywords, variables, numbers and texts. A red line marks the missing bracket in line 6, and the list Problems below names it." width="100%">
</p>

## Download

The first packages are not here yet. Each one will be in the folder of its tool:

- Camstar Treeview: [camstar-treeview](https://github.com/jnt-digital/JnTTools/tree/main/camstar-treeview)
- Opcenter Transaction Log: [opcenter-log](https://github.com/jnt-digital/JnTTools/tree/main/opcenter-log)

The two highlighters have their own repositories, and you can download them now: [Transaction Log Highlighter](https://github.com/jnt-digital/Camstar-Opcenter-Transaction-Log-Highlighter) and [Business Rule Highlighter](https://github.com/jnt-digital/Camstar-Opcenter-Business-Rule-Highlighter).

## License

You can use each released tool free of charge for 60 days. After that it needs a license file from JNT Digital. The file is free of charge for customers of its services.

To get one, write to [jan.tichy@jnt-digital.net](mailto:jan.tichy@jnt-digital.net). The terms of the released tools are in the [license overview](https://github.com/jnt-digital/JnTTools/blob/main/LICENSE.md).

The two highlighters are not under these terms. They are free under the GNU General Public License, version 3 or any later version, and need no license file.

## Questions and problems

Write to [jan.tichy@jnt-digital.net](mailto:jan.tichy@jnt-digital.net). Please do not open a GitHub issue, because everyone can read it and a log can hold customer data.

## About JnT Digital

Your Opcenter Execution Partner. More at [www.jnt-digital.net](https://www.jnt-digital.net).

The tools are not products of Siemens. Siemens, Opcenter and Camstar are names of Siemens or its affiliates and only say what the tools work with.
