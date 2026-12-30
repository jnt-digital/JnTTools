# Save time and money on your Opcenter changes

<p>
  <img src="assets/banner.png" alt="JnT Digital. Tools for Opcenter Execution. Deploy, test and find errors faster." width="100%">
</p>

**Know what you deploy, test it again after each change, and find errors faster.** Tools for Opcenter Execution, formerly Camstar.

All features and videos are on **[downloads.jnt-digital.net](https://downloads.jnt-digital.net/)**. Click on a tool or a picture to open its page.

## How the tools work together

Develop, keep each version in Git, deploy, test. Then the next change starts. You can also use each tool alone.

<a href="https://downloads.jnt-digital.net/#together"><img src="assets/tools-flow.png" width="100%" alt="Four steps, one after the other. 1. Develop: CLFs in your editor, modeling objects in bulk. 2. Version: Git keeps each version as text, with the person who committed it. 3. Deploy: with Jenkins, one package from Git to DEV and QUAL. 4. Test: the same tests again, with a report. The results can go to Jira Xray, optional. When a test is green, a person approves the package for PROD. When a test is red, find the reason in the log and correct it, then the way starts again at step 1. The requirements can be in Jira too, optional, linked with the tests."></a>

A person starts each deployment and each test run. Git Logo by [Jason Long](https://bsky.app/profile/jasonlong.me), [CC BY 3.0](https://creativecommons.org/licenses/by/3.0/). Jenkins logo by the [Jenkins project](https://jenkins.io/), [CC BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0/).

## Tools for deployment, testing and modeling

They take the manual work out of a change. All pictures show demo data or a test system.

<table>
<tr><th align="left">Tool</th><th align="left" width="250">Screenshot</th><th align="left" width="250">Video</th></tr>
<tr>
<td valign="top"><a href="https://downloads.jnt-digital.net/automated-deployment/"><b>Automated Deployment</b></a><br><b>Deploy your Opcenter changes with fewer manual steps, and know in detail what happens.</b> Put your changes into Git. The tool sees what is in the release and runs only the steps this release needs.<br>For Opcenter Execution, with Jenkins and PowerShell</td>
<td valign="top" width="250"><a href="https://downloads.jnt-digital.net/automated-deployment/"><img src="assets/start-deployment.png" width="250" alt="Part of the HTML report with demo data. The Portal page and four REST APIs have the status Running. Two test transactions have the result Passed."></a><br>Example with demo data.</td>
<td valign="top" width="250"><a href="https://downloads.jnt-digital.net/automated-deployment/"><img src="media/demo-automated-deployment-full.jpg" width="250" alt="Start picture of the Automated Deployment demo video."></a><br><a href="https://downloads.jnt-digital.net/automated-deployment/">Watch the video</a></td>
</tr>
<tr>
<td valign="top"><a href="https://downloads.jnt-digital.net/automated-testing/"><b>Automated Testing</b></a><br><b>Test your modeling again after each change, and get the report with it.</b> Tests in plain words, with or without Jira Xray. Repeat your checks before production. The report can support your OQ and PQ.<br>For the portal of Opcenter Execution</td>
<td valign="top" width="250"><a href="https://downloads.jnt-digital.net/automated-testing/"><img src="assets/start-testing.png" width="250" alt="The test report. The portal refused the transaction, because the container is on hold. The next line says Pass: the transaction was refused as expected."></a></td>
<td valign="top" width="250"><a href="https://downloads.jnt-digital.net/automated-testing/"><img src="media/demo-automated-testing-full.jpg" width="250" alt="Start picture of the Automated Testing demo video."></a><br><a href="https://downloads.jnt-digital.net/automated-testing/">Watch the video</a></td>
</tr>
<tr>
<td valign="top"><a href="https://downloads.jnt-digital.net/modeling-version-control/"><b>Modeling Version Control (MVC)</b></a><br><b>Export, compare and import your modeling in bulk.</b> Bulk export and import, also with your Excel loaders. Compare servers, and know what changed.<br>For Windows and Opcenter Execution</td>
<td valign="top" width="250"><a href="https://downloads.jnt-digital.net/modeling-version-control/"><img src="assets/start-mvc.png" width="250" alt="A list of demo packages. The columns DEV, QA and PROD show Done or Open for each package."></a></td>
<td valign="top" width="250"><a href="https://downloads.jnt-digital.net/modeling-version-control/"><img src="media/demo-mvc-full.jpg" width="250" alt="Start picture of the Modeling Version Control (MVC) demo video."></a><br><a href="https://downloads.jnt-digital.net/modeling-version-control/">Watch the video</a></td>
</tr>
<tr>
<td valign="top"><a href="https://downloads.jnt-digital.net/ctt-builder/"><b>CTT Builder</b></a><br><b>Build test scripts from Excel, and get the results in one report.</b> For tests and loading data with the CamstarLoadTester.<br>The app sends nothing to a server. You run the script in the CamstarLoadTester.<br>For Windows and the CamstarLoadTester of Siemens</td>
<td valign="top" width="250"><a href="https://downloads.jnt-digital.net/ctt-builder/"><img src="assets/start-ctt.png" width="250" alt="The steps of a demo script at the left side. At the right side the request of the step Hold, with each field and its value."></a></td>
<td valign="top" width="250"><a href="https://downloads.jnt-digital.net/ctt-builder/"><img src="media/demo-ctt-builder-full.jpg" width="250" alt="Start picture of the CTT Builder demo video."></a><br><a href="https://downloads.jnt-digital.net/ctt-builder/">Watch the video</a></td>
</tr>
<tr>
<td valign="top"><a href="https://downloads.jnt-digital.net/shopfloor-ui/"><b>JNT Shopfloor UI</b></a>, in development<br><b>Built for the operators, with full use of the screen.</b> The state, the next step and the list of containers on one page.<br>For Opcenter Execution, in the web browser</td>
<td valign="top" width="250"><a href="https://downloads.jnt-digital.net/shopfloor-ui/"><img src="assets/start-shopfloor.png" width="250" alt="The page Release shows the container DEMO-0032 with a yellow line: On hold, machine stopped."></a></td>
<td valign="top" width="250"><a href="https://downloads.jnt-digital.net/shopfloor-ui/"><img src="media/demo-shopfloor-ui-full.jpg" width="250" alt="Start picture of the JNT Shopfloor UI demo video."></a><br><a href="https://downloads.jnt-digital.net/shopfloor-ui/">Watch the video</a></td>
</tr>
</table>

## Plugins for Notepad++ and VS Code

They run in the editor that you already use. The pictures show invented data.

<table>
<tr><th align="left">Tool</th><th align="left" width="250">Screenshot</th><th align="left" width="250">Video</th></tr>
<tr>
<td valign="top"><a href="https://downloads.jnt-digital.net/camstar-treeview/"><b>Camstar Treeview</b></a><br><b>Find the reason for a failed or slow transaction faster.</b> The transaction log becomes a tree with the exception, the slow queries and the values.<br>Works in Notepad++</td>
<td valign="top" width="250"><a href="https://downloads.jnt-digital.net/camstar-treeview/"><img src="assets/start-treeview.png" width="250" alt="Camstar Treeview with the option Only errors. The path ends at the exception."></a></td>
<td valign="top" width="250"><a href="https://downloads.jnt-digital.net/camstar-treeview/"><img src="media/demo-treeview-full.jpg" width="250" alt="Start picture of the Camstar Treeview demo video."></a><br><a href="https://downloads.jnt-digital.net/camstar-treeview/">Watch the video</a></td>
</tr>
<tr>
<td valign="top"><a href="https://downloads.jnt-digital.net/transaction-log-highlighter/"><b>Transaction Log Highlighter</b></a><br><b>Find the root cause in a log with less effort.</b> Colors show what ran and where the exception is.<br>Works in Notepad++</td>
<td valign="top" width="250"><a href="https://downloads.jnt-digital.net/transaction-log-highlighter/"><img src="assets/start-log-highlighter.png" width="250" alt="Lines of a demo log in Notepad++. Depth, CDO, Exec, parameters, variables and texts have their own colors."></a></td>
<td valign="top" width="250"><a href="https://downloads.jnt-digital.net/transaction-log-highlighter/"><img src="media/demo-log-highlighter-full.jpg" width="250" alt="Start picture of the Transaction Log Highlighter demo video."></a><br><a href="https://downloads.jnt-digital.net/transaction-log-highlighter/">Watch the video</a></td>
</tr>
<tr>
<td valign="top"><a href="https://downloads.jnt-digital.net/business-rule-highlighter/"><b>Business Rule Highlighter</b></a><br><b>Write and read CLFs with less effort, and notice mistakes earlier.</b> Colors and folding for CLFs.<br>Works in Notepad++</td>
<td valign="top" width="250"><a href="https://downloads.jnt-digital.net/business-rule-highlighter/"><img src="assets/start-clf-highlighter.png" width="250" alt="The first lines of a colored CLF in Notepad++."></a></td>
<td valign="top" width="250"><a href="https://downloads.jnt-digital.net/business-rule-highlighter/"><img src="media/demo-clf-highlighter-full.jpg" width="250" alt="Start picture of the Business Rule Highlighter demo video."></a><br><a href="https://downloads.jnt-digital.net/business-rule-highlighter/">Watch the video</a></td>
</tr>
<tr>
<td valign="top"><a href="https://downloads.jnt-digital.net/opcenter-log/"><b>Opcenter Transaction Log</b></a><br><b>Find the reason for a failed or slow transaction faster, in VS Code.</b> The same tree as in Camstar Treeview, with the way to the code.<br>Works in VS Code</td>
<td valign="top" width="250"><a href="https://downloads.jnt-digital.net/opcenter-log/"><img src="assets/start-vscode.png" width="250" alt="The tree in VS Code. The path ends at the exception under dmoStopLot."></a></td>
<td valign="top" width="250"><a href="https://downloads.jnt-digital.net/opcenter-log/"><img src="media/demo-opcenter-log-full.jpg" width="250" alt="Start picture of the Opcenter Transaction Log demo video."></a><br><a href="https://downloads.jnt-digital.net/opcenter-log/">Watch the video</a></td>
</tr>
<tr>
<td valign="top"><a href="https://downloads.jnt-digital.net/opcenter-metadata-tool/"><b>Opcenter Metadata Tool</b></a>, in preparation<br><b>Your CLFs as code, with checks while you write.</b> Open your InSite MDB in VS Code. Read, search, compare and check your CLFs, without opening the Designer.<br>Works in VS Code</td>
<td valign="top" width="250"><a href="https://downloads.jnt-digital.net/opcenter-metadata-tool/"><img src="assets/start-metadata.png" width="250" alt="An invented CLF in VS Code. A red line marks the missing bracket."></a></td>
<td valign="top" width="250"><a href="https://downloads.jnt-digital.net/opcenter-metadata-tool/"><img src="media/demo-metadata-tool-full.jpg" width="250" alt="Start picture of the Opcenter Metadata Tool demo video."></a><br><a href="https://downloads.jnt-digital.net/opcenter-metadata-tool/">Watch the video</a></td>
</tr>
</table>

## Download

The packages of Camstar Treeview and Opcenter Transaction Log are not here yet. The page of each tool says how to get it.

You can download the two highlighters now: [Transaction Log Highlighter](https://github.com/jnt-digital/Camstar-Opcenter-Transaction-Log-Highlighter) and [Business Rule Highlighter](https://github.com/jnt-digital/Camstar-Opcenter-Business-Rule-Highlighter).

## License

You can use each released tool free of charge for 60 days. After that it needs a license file from JNT Digital. The file is free of charge for customers of its services.

To get one, write to [jan.tichy@jnt-digital.net](mailto:jan.tichy@jnt-digital.net). The terms of the released tools are in the [license overview](https://github.com/jnt-digital/JnTTools/blob/main/LICENSE.md).

The two highlighters are not under these terms. They are free under the GNU General Public License, version 3 or any later version, and need no license file.

## Questions and problems

Write to [jan.tichy@jnt-digital.net](mailto:jan.tichy@jnt-digital.net). Please do not open a GitHub issue, because everyone can read it and a log can hold customer data.

## Talk to us

Bring one Opcenter task that takes too long. In 30 minutes we look at it together, and you hear if and how we can help. [Book a 30-minute call](https://calendly.com/jan-tichy-jnt-digital/30min?utm_source=github&utm_medium=readme&utm_campaign=jnt-tools)

## About JnT Digital

Your Opcenter Execution Partner. We join your project for development, testing, deployment and upgrades. More at [www.jnt-digital.net](https://www.jnt-digital.net).

The tools are not products of Siemens. Siemens, Opcenter and Camstar are names of Siemens or its affiliates and only say what the tools work with. Git and the Git logo are either registered trademarks or trademarks of Software Freedom Conservancy, Inc., corporate home of the Git Project, in the United States and/or other countries. Jenkins® is a registered trademark of LF Charities Inc. JNT Digital is independent of both projects. Jira is a trademark of Atlassian. Xray is a trademark of Sembi or its affiliates. JnT Digital is not connected with these companies.

Sound effects in the videos: Nikko Hunt's Sound Design Essentials © 2021 by Nikko Hunt, [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), shortened and mixed.
