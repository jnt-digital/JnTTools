# JnTTools

<p>
  <img src="assets/banner.png" alt="JnT Digital. Tools for Opcenter Execution, for Notepad++ and VS Code." width="100%">
</p>

**Know what you deploy, test it again after each change, and find errors faster.** The tools of JnT Digital for people who work with Opcenter Execution, formerly Camstar. Click on a tool to see its features on [downloads.jnt-digital.net](https://downloads.jnt-digital.net/).

## Plugins for Notepad++ and VS Code

| Tool | Screenshot | Video |
|---|---|---|
| [**Camstar Treeview**](https://downloads.jnt-digital.net/camstar-treeview/)<br>**Find the reason for a failed or slow transaction faster.** The transaction log becomes a tree with the exception, the slow queries and the values.<br>Works in Notepad++ | <a href="https://downloads.jnt-digital.net/camstar-treeview/"><img src="assets/start-treeview.png" width="340" alt="Camstar Treeview with the option Only errors. The path ends at the exception."></a> | [Watch](https://downloads.jnt-digital.net/camstar-treeview/) |
| [**Transaction Log Highlighter**](https://downloads.jnt-digital.net/transaction-log-highlighter/)<br>**Find the root cause in a log with less effort.** Colors show what ran and where the exception is.<br>Works in Notepad++ | <a href="https://downloads.jnt-digital.net/transaction-log-highlighter/"><img src="assets/start-log-highlighter.png" width="340" alt="Lines of a demo log in Notepad++. Depth, CDO, Exec, parameters, variables and texts have their own colors."></a> | No video |
| [**Business Rule Highlighter**](https://downloads.jnt-digital.net/business-rule-highlighter/)<br>**Write and read CLFs with less effort, and notice mistakes earlier.** Colors and folding for CLFs.<br>Works in Notepad++ | <a href="https://downloads.jnt-digital.net/business-rule-highlighter/"><img src="assets/start-clf-highlighter.png" width="340" alt="The first lines of a colored CLF in Notepad++."></a> | No video |
| [**Opcenter Transaction Log**](https://downloads.jnt-digital.net/opcenter-log/)<br>**Find the reason for a failed or slow transaction faster, in VS Code.** The same tree as in Camstar Treeview, with the way to the code.<br>Works in VS Code | <a href="https://downloads.jnt-digital.net/opcenter-log/"><img src="assets/start-vscode.png" width="340" alt="The tree in VS Code. The path ends at the exception under dmoStopLot."></a> | [Watch](https://downloads.jnt-digital.net/opcenter-log/) |
| [**Opcenter Metadata Tool**](https://downloads.jnt-digital.net/opcenter-metadata-tool/), in preparation<br>**Your CLFs as code, with checks while you write.** Open your InSite MDB in VS Code. Read, search, compare and check your CLFs, without opening the Designer.<br>Works in VS Code | <a href="https://downloads.jnt-digital.net/opcenter-metadata-tool/"><img src="assets/start-metadata.png" width="340" alt="An invented CLF in VS Code. A red line marks the missing bracket."></a> | Comes later |

## Other tools

| Tool | Screenshot | Video |
|---|---|---|
| [**Automated Deployment**](https://downloads.jnt-digital.net/automated-deployment/)<br>**Deploy your Opcenter changes with fewer manual steps, and know in detail what happens.** Put your changes into Git. The tool sees what is in the release and runs only the steps this release needs.<br>For Opcenter Execution, with Jenkins and PowerShell | <a href="https://downloads.jnt-digital.net/automated-deployment/"><img src="assets/start-deployment.png" width="340" alt="Part of the HTML report with demo data. The Portal page and four REST APIs have the status Running. Two test transactions have the result Passed."></a><br>Example with demo data. | [Watch](https://downloads.jnt-digital.net/automated-deployment/) |
| [**Automated Testing**](https://downloads.jnt-digital.net/automated-testing/)<br>**Test your modeling again after each change, and get the report with it.** Tests in plain words, with or without Jira Xray. See side effects before production. The report supports your IQ, OQ and PQ.<br>For the portal of Opcenter Execution | <a href="https://downloads.jnt-digital.net/automated-testing/"><img src="assets/start-testing.png" width="340" alt="The test report. The portal refused the transaction, because the container is on hold. The next line says Pass: the transaction was refused as expected."></a> | [Watch](https://downloads.jnt-digital.net/automated-testing/)<br>A real run on a test system, shown faster. |
| [**Modeling Version Control (MVC)**](https://downloads.jnt-digital.net/modeling-version-control/)<br>**Export, compare and import your modeling in bulk.** Bulk export and import, also with your Excel loaders. Compare servers, and know what changed.<br>For Windows and Opcenter Execution | <a href="https://downloads.jnt-digital.net/modeling-version-control/"><img src="assets/start-mvc.png" width="340" alt="A list of demo packages. The columns DEV, QA and PROD show Done or Open for each package."></a> | [Watch](https://downloads.jnt-digital.net/modeling-version-control/)<br>Example with demo data. Waiting times are left out. |
| [**CTT Builder**](https://downloads.jnt-digital.net/ctt-builder/)<br>**Build test scripts from Excel, and get the results in one report.** For tests and loading data with the CamstarLoadTester.<br>The app sends nothing to a server. You run the script in the CamstarLoadTester.<br>For Windows and the CamstarLoadTester of Siemens | <a href="https://downloads.jnt-digital.net/ctt-builder/"><img src="assets/start-ctt.png" width="340" alt="The steps of a demo script at the left side. At the right side the request of the step Hold, with each field and its value."></a> | [Watch](https://downloads.jnt-digital.net/ctt-builder/)<br>Example with demo data. Waiting times are left out. |
| [**JNT Shopfloor UI**](https://downloads.jnt-digital.net/shopfloor-ui/), in development<br>**Built for the operators, with full use of the screen.** The state, the next step and the list of containers on one page.<br>For Opcenter Execution, in the web browser | <a href="https://downloads.jnt-digital.net/shopfloor-ui/"><img src="assets/start-shopfloor.png" width="340" alt="The page Release shows the container DEMO-0032 with a yellow line: On hold, machine stopped."></a> | [Watch](https://downloads.jnt-digital.net/shopfloor-ui/)<br>Example with demo data. Waiting times are left out. |

The pictures show invented data. The pictures of Automated Testing come from a real test system.

## Download

The packages of Camstar Treeview and Opcenter Transaction Log are not here yet. The page of each tool says how to get it.

You can download the two highlighters now: [Transaction Log Highlighter](https://github.com/jnt-digital/Camstar-Opcenter-Transaction-Log-Highlighter) and [Business Rule Highlighter](https://github.com/jnt-digital/Camstar-Opcenter-Business-Rule-Highlighter).

## License

You can use each released tool free of charge for 60 days. After that it needs a license file from JNT Digital. The file is free of charge for customers of its services.

To get one, write to [jan.tichy@jnt-digital.net](mailto:jan.tichy@jnt-digital.net). The terms of the released tools are in the [license overview](https://github.com/jnt-digital/JnTTools/blob/main/LICENSE.md).

The two highlighters are not under these terms. They are free under the GNU General Public License, version 3 or any later version, and need no license file.

## Questions and problems

Write to [jan.tichy@jnt-digital.net](mailto:jan.tichy@jnt-digital.net). Please do not open a GitHub issue, because everyone can read it and a log can hold customer data.

## About JnT Digital

Your Opcenter Execution Partner. More at [www.jnt-digital.net](https://www.jnt-digital.net).

The tools are not products of Siemens. Siemens, Opcenter and Camstar are names of Siemens or its affiliates and only say what the tools work with. Git and the Git logo are either registered trademarks or trademarks of Software Freedom Conservancy, Inc., corporate home of the Git Project, in the United States and/or other countries. Jenkins® is a registered trademark of LF Charities Inc. JNT Digital is independent of both projects.
