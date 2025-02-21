# Jira-Automation
Jira Automation to open, edit and close issues using ansible

Jira API docs
==============
* Agile Board: [https://developer.atlassian.com/cloud/jira/software/rest/api-group-issue/#api-rest-agile-1-0-issue-issueidorkey-get]
* Jira Board: [https://docs.atlassian.com/jira-software/REST/9.17.0/#agile/1.0/board/{boardId}/sprint-getAllSprints]
* Get SprintID: [https://community.atlassian.com/t5/Jira-questions/Fetch-SprintID-via-JIRA-REST-API/qaq-p/461370]
* Auto-Assign Sprint: [https://community.atlassian.com/t5/Jira-questions/Assign-a-new-issue-to-a-named-sprint-automaticly/qaq-p/2378075]
* Jira General API: [https://developer.atlassian.com/cloud/jira/platform/rest/v3/api-group-issue-resolutions/#api-rest-api-3-resolution-post]

How to use it
=============
Start by launching the Get-Sprint ID, to gather the ID related to the project Name. After that save the ID presented in the printed output, because you'll need it for each of the automations.

Next dependent of what you want to do, you can launch the close-issue to resolve the issue that is **IN PROGRESS** or **OPEN**, can launch the create issue for creating a issue/task or epic in jira and also can launch the edit issue to edit an open issue.

Close Issue - Automation details
================================
**uri:** <insert your jira url>
**username:** <insert your username>
**password:** < insert your password> *Will be encrypted
**issue:** <insert issue number (gathered on get-issue playbook)>
**operation:** <choose the type of operation (transition (aka Resolve)>
**description:** <insert your description you want>
**Resolution Data:** < insert the resolution date in format yyyy-mm-dd>

Create Issue - Automation details
=================================
**uri:** <insert your jira url>
**username:** <insert your username>
**password:** <insert your password> *Will be encrypted
**project:** <choose your project name>
**operation:** <choose the type of operation (create)>
**summary:** <insert the jira title you want for your task/issue>
**description:** <insert your description to be inside jira>
**issuetype:** <choose the type of issue (task/issue)
**assignee:** <passed the variable to auto-assign to the user who's logging in>
**name:** <choose the type of priority (blocker/critical/major/minor/trivial)>
**custom_field_10100:** <insert the sprintID> *ID is gathered when run the get-sprint automation
**labels:** <labels for your jira, typically the environment>

Edit Issue - Automation details
================================
**uri:** <insert your jira url>
**username:** <insert your username>
**password:** <insert your password> *Will be encrypted
**project:** <choose your project name>
**operation:** <type of operation (default: edit)>
**issue:** <insert the issue number you want to edit>
**summary:** <insert the jira title you want for your task/issue>
**description:** <insert your task/issue description>
**issuetype:** <choose the type of issue (task/issue)>
**assignee:** <passed the variable to auto-assign to the user who's logging in>
**name:** <choose the type of priority (blocker/critical/major/minor/trivial)>
**labels:** <labels for your jira, typically the environment>

Get Sprint ID - Automation details
==================================
**url:** "<insert your jira url here>/rest/agile/1.0/board/{{ boardID}}/sprint?state=active" # could be state=all/state=closed/
**user:** <insert you username>
**password:** <insert your password>
**method:** GET
**body_format:** json
**Authorization:** <passed the variable to get the user and password as base64 and used in basic authentication>
