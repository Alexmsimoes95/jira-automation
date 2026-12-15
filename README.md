# Jira-Automation

Automation to open, edit and close issues on jira platform using ansible

How to use it
=============
Start by launching the Get-Sprint ID, to gather the ID related to the project Name. After that save the ID presented in the printed output, because you'll need it for each of the automations.

Next dependent of what you want to do, you can launch the close-issue to resolve the issue that is **IN PROGRESS** or **OPEN**, can launch the create issue for creating a issue/task or epic in jira and also can launch the edit issue to edit an open issue.

- [x] Run the Get-Sprint ID first
- [x] Write down the number in ID field
- [ ] Run the job you want

Important Notes
===============

> [!IMPORTANT]
> Field **custom_field_10100** could be different for each jira configuration

Default Values
==============
* **uri:** `insert your jira url`
* **username:** `insert your username`
* **password:** `insert your password` *Will be encrypted


Get Sprint ID - Automation details
==================================
```
# TRANSFORM USER/PASSWORD IN BASE64
- name: Transforme base64
  shell: "echo '{{user}}:{{pass}}' | base64"
  register: baseuser

# GET SprintID
- name: Get Sprint ID
  uri:
    url: "{{ url }}/rest/agile/1.0/board/{{ boardID}}/sprint?state=active" # could be state=all/state=closed/
    user: "{{ user }}"
    password: "{{ pass }}"
    method: GET
    body_format: json
    headers:
      Authorization: "Basic {{ baseuser }}"
    force_basic_auth: True
  register: sprintID

- name: Result of SprintID
  debug:
    var: sprintID
```
* **method:** `GET`
* **body_format:** `json`
* **Authorization:** `Passed the variable to get the user and password as base64 and used in basic authentication`

Create Issue - Automation details
=================================
```
## CREATE ISSUE
- name: Create an issue using AWX
  community.general.jira:
    uri: "{{ url }}"
    username: "{{ user }}"
    password: "{{ pass }}"
    project: "{{ project }}"
    operation: "{{ type }}" #create/edit/transition(resolve)
    summary: "{{ jira_title }}" #title
    description: "{{ descript }}"
    issuetype: "{{ issue_type }}" # task/issue/bug/epic
    assignee: "{{ user }}" # user to assign
    fields:
      priority: 
        name: "{{ urgency }}" # blocker/critical/major/minor/trivial
      customfield_10100: "{{ sprintID }}" # sprint ID
      labels: "{{ envi }}" # environment labels
  register: issue_create

- name: Results of Create Issue
  debug:
    var: issue_create
```
* **project:** `choose your project name`
* **operation:** `choose the type of operation (create)`
* **summary:** `insert the jira title you want for your task/issue`
* **description:** `insert your description to be inside jira`
* **issuetype:** `choose the type of issue (task/issue)`
* **assignee:** `passed the variable to auto-assign to the user who's logging in`
* **name:** `choose the type of priority (blocker/critical/major/minor/trivial)`
* **custom_field_10100:** `insert the sprintID` *ID is gathered when run the get-sprint automation
* **labels:** `labels for your jira, typically the environment`

Edit Issue - Automation details
================================
```
# EDIT Issue
- name: Edit an issue using AWX
  community.general.jira:
    uri: "{{ url }}"
    username: "{{ user }}"
    password: "{{ pass }}"
    project: "{{ project }}" # project
    operation: "{{ type }}" # create/edit/transition (aka resolve)
    issue: "{{ issue }}" # jira number
    status: Edit Issue
    fields:
      summary: "{{ jira_title }}" # title
      description: "{{ descript }}"
      assignee: "{{ user }}" # assign user
      issuetype: "{{ issue_type }}" # task/issue/bug/epic
      priority:
        name: "{{ urgency }}" # blocker/critical/major/minor/trivial
      labels: "{{ envi }}" # environment labels
    register: issue_edit

- name: Results of Comment Issue
  debug:
    var: issue_edit
```
* **project:** `choose your project name`
* **operation:** `type of operation (default: edit)`
* **issue:** `insert the issue number you want to edit`
* **summary:** `insert the jira title you want for your task/issue`
* **description:** `insert your task/issue description`
* **issuetype:** `choose the type of issue (task/issue)`
* **assignee:** `passed the variable to auto-assign to the user who's logging in`
* **name:** `choose the type of priority (blocker/critical/major/minor/trivial)`
* **labels:** `labels for your jira, typically the environment`

Close Issue - Automation details
================================
```
# Resolving an issue
- name: Resolve the issue using AWX
  community.general.jira:
    uri: "{{ url }}"
    username: "{{ user }}"
    password: "{{ pass }}"
    issue: "{{ issue.meta.key }}" # issue number
    operation: "{{ type }}" # transition (aka Resolve)
    status: Resolve Issue
    fields:
      resolution:
        name: Fixed
        description: "{{ descript }}"
        Resolution Date: "{{ fixdate }}" # date of close
  register: issue_resolve

- name: Results of Resolve Issue
  debug: var=issue_resolve.stdout
```
* **issue:** `insert issue number (gathered on get-issue playbook)`
* **operation:** `choose the type of operation (transition (aka Resolve)`
* **description:** `insert your description you want`
* **Resolution Data:** `insert the resolution date in format yyyy-mm-dd`

Jira API docs
==============
* Agile Board: `https://developer.atlassian.com/cloud/jira/software/rest/api-group-issue/#api-rest-agile-1-0-issue-issueidorkey-get`
* Jira Board: `https://docs.atlassian.com/jira-software/REST/9.17.0/#agile/1.0/board/{boardId}/sprint-getAllSprints`
* Get SprintID: `https://community.atlassian.com/t5/Jira-questions/Fetch-SprintID-via-JIRA-REST-API/qaq-p/461370`
* Auto-Assign Sprint: `https://community.atlassian.com/t5/Jira-questions/Assign-a-new-issue-to-a-named-sprint-automaticly/qaq-p/2378075`
* Jira General API: `https://developer.atlassian.com/cloud/jira/platform/rest/v3/api-group-issue-resolutions/#api-rest-api-3-resolution-post`
