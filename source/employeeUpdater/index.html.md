---
title: Advanced employee updater

language_tabs:
  - json
  - shell

search: false
---

# Advanced employee updater introduction

The advanced employee updater is designed to allow dynamic and customizable employee provisioning and de-provisioning in Expensify. It will allow you to:

   - Provision employees into Expensify policies based on customizable fields, such as employee department, country, job code, etc.
   - De-provision employees from Expensify, based on customizable fields, such as termination date
   - Assign employees to Expensify domain groups based on customizable fields, such as employee department, country, job code, etc.
   - Automatically invite managers to policies they have subordinates on
   - Automatically detect employee email address changes, and merge both addresses into the same account
   - Import additional information from the employee feed into Expensify, to reuse for custom data export

<aside class="notice">
This document assumes that you are already familiar with the Expensify API. To get more general information on authentication and request formats, please check out <a href="../">this documentation</a>.
</aside>

# API Principles

> Employee feed examples with various amounts of information provided:

```json
[
    {
        "employeeEmail": "employee@domain.com",
        "managerEmail": "manager@domain.com",
        "policyID": "0123456789ABCDEF",
        "employeeID": "12345"
    },
    {
        "employeeEmail": "manager@domain.com",
        "managerEmail": "ceo@domain.com",
        "policyID": "0123456789ABCDEF",
        "employeeID": "34567"
    }
]
```

```json
[
    {
        "employeeEmail": "employee@domain.com",
        "managerEmail": "manager@domain.com",
        "policyID": "0123456789ABCDEF",
        "employeeID": "12345",
        "firstName": "John",
        "lastName": "Doe",
        "customField2": "ABC123",
        "approvalLimit": 12300,
        "overLimitApprover": "audit@domain.com",
        "isTerminated": false,
        "workerStatus": "On Leave",
        "additionalPolicyIDs": ["ABCDEF0123456789", "456789ABCDEF0123"],
        "defaultTags": ["Engineering", "North America"]
    },
    {
        "employeeEmail": "manager@domain.com",
        "managerEmail": "ceo@domain.com",
        "policyID": "0123456789ABCDEF",
        "employeeID": "34567",
        "firstName": "Michael",
        "lastName": "Scott",
        "customField1": "ZZZ333",
        "customField2": "BCD345",
        "isTerminated": false
    }
]
```

The job uses a JSON list of objects representing employees to provision.

### Required employee fields

Field name | Type | Description
---------- | ---- | -----------
employeeEmail | String | The email address of the employee
managerEmail | String | Who the employee should submit reports to
employeeID | String | Unique, constant external identifier of the employee. It is used to detect email address changes
policyID | String | The ID of the policy the employee should be invited to

### Optional employee fields

Field name | Type | Description
---------- | ---- | -----------
firstName | String | First name of the employee in Expensify. Does not overwrite values manually set by the employee in their Expensify account
lastName | String | Last name of the employee in Expensify. Does not overwrite values manually set by the employee in their Expensify account
customField1 | String | Custom field, displayed in the "Custom Field 1"
customField2 | String | Custom field, displayed in the "Custom Field 2"
approvalLimit | Integer | If passed, determines who the employee should forward the report to when they approve reports over `overLimitApprover`
overLimitApprover | String | Who the manager should forward reports to if a report is over `approvalLimit`. Required if an `approvalLimit` is specified
limitApprover | String | Alias for `overLimitApprover`
workerStatus | String | If "On Leave", they won't be added as any employee's manager. They'll be replaced by their own manager
isTerminated | Boolean | If set to true, the employee will be removed from the `policyID`, and the limits of their Expensify Cards will be set to 0. If `additionalPolicyIDs` is also passed, the employee is moved to those policies instead, and their Expensify Cards are not changed
domainGroupID | String | The ID of the domain group this domain member should be added to<br/><i>See note below</i>.
approvesTo | String | If a valid email address is passed, determines who the employee should forward the report to
role | String | One of `user`, `auditor`, `admin`, `cardAdmin`, `paymentsAdmin`, `peopleAdmin`, `approveOnly`, `guest`. If passed, specifies the role of the account in the `policyID` policy in Expensify. It also applies to the `additionalPolicyIDs` policies and to the policies where the employee is added as an approver, unless one of the fields below sets a different role for them. Policy owners and the account running the request cannot have their role changed on any policy.<br/><i>See [Employee roles](#employee-roles) below</i>.
additionalPolicyIDs | JSON array | List of additional policies the employee should be added to
additionalPolicyIDsRole | String | One of `user`, `auditor`, `admin`, `cardAdmin`, `paymentsAdmin`, `peopleAdmin`, `approveOnly`, `guest`. If passed, specifies the role of the employee in all of their `additionalPolicyIDs` policies. It overrides `defaultAdditionalPolicyIDRole`.<br/><i>See [Roles on other policies](#roles-on-other-policies) below</i>.
crossPolicyApproversRole | String | One of `user`, `auditor`, `admin`, `cardAdmin`, `paymentsAdmin`, `peopleAdmin`, `approveOnly`, `guest`. If passed, specifies the role of the employee in the policies where Expensify adds them as an approver because `shouldFixApprovalChains` is `true`. It overrides `defaultCrossPolicyApproverRole`.<br/><i>See [Roles on other policies](#roles-on-other-policies) below</i>.
shouldRemoveFromUnassignedPolicies | Boolean | Whether to remove an employee from policies they're not direcly assigned to via `policyID`, `additionalPolicyIDs`, or as another employee's `managerEmail`. Defaults to `false`.
defaultTags | JSON Array | Default tag values when the employee creates an expense on that policy.

<aside class="notice">
    <strong>Important note on <code>employeeID</code></strong>: the <code>employeeID</code> field is used to detect when an employee's email address changes on your end. We set the new email as the primary login and switch the old email to a <a href="https://community.expensify.com/discussion/4432/how-to-add-a-secondary-login" target="_blank">secondary login</a>. Be careful using production employee IDs for testing purposes. Additionally, this field will automatically populate Custom Field 1 with its value in the Policy Members table for a given user, as long as no other custom value is passed to that field. Ensure Custom Field 1 is not utilized for other data in the policy before implementing the Advanced Employee Updater.
</aside>
<aside class="notice">
    <strong>Important note on <code>domainGroupID</code></strong>: Domain group assignment is only performed if <strong>all</strong> employee objects have a non-null <code>domainGroupID</code> specified. If any employee is not passed a <code>domainGroupID</code>, then domain groups are not assigned for any employee.
</aside>

### Employee roles

Value | Role in Expensify | Description
----- | ----------------- | -----------
`user` | Member | Submit and approve reports
`auditor` | Auditor | View and comment on reports
`admin` | Workspace Admin | Manage reports and policy settings
`cardAdmin` | Card Admin | Manage the policy's cards
`paymentsAdmin` | Payments Admin | Manage the policy's payments
`peopleAdmin` | People Admin | Manage members and approval workflows
`approveOnly` | Approve-only | Approve reports, without creating expenses
`guest` | Guest | Submit reports with limited visibility of the policy

<aside class="notice">
    <strong>Important note on Control-only roles</strong>: Collect policies only support the <code>user</code> and <code>admin</code> roles. All other roles need a Control policy. If you pass another role for an employee of a Collect policy, Expensify gives the employee the <code>user</code> role on that policy only. The employee keeps the requested role on their other policies. The update does not fail. Expensify lists each change in <code>roleAdjustments</code> in the response and in the summary email.
</aside>
<aside class="notice">
    <strong>Important note on <code>approveOnly</code></strong>: Approve-only members can't create expenses on the policy. For this reason, Expensify does not give the <code>approveOnly</code> role to an employee if:
    <ul>
        <li>They have an Expensify Card or a company card assigned on the policy</li>
        <li>The policy is their primary policy</li>
        <li>Their domain group restricts them to the policy</li>
    </ul>
    If Expensify refuses the <code>approveOnly</code> role for an employee, the job does not fail. Expensify gives the employee the <code>user</code> role on that policy only. Expensify continues with the other employees and lists the change in <code>roleAdjustments</code>. The next run requests <code>approveOnly</code> again. If the reason for the refusal still exists, Expensify uses <code>user</code> again and lists the change again.
    A dry run never shows these refusals, because Expensify only learns about a refusal when it updates the policy. The summary of a dry run can show <code>approveOnly</code> for an employee who gets <code>user</code> in a real run.
    <br>The job also uses <code>setEmployeePrimaryPolicy</code>. A primary policy cannot give the <code>approveOnly</code> role. If the row has the <code>approveOnly</code> role and the job would set its <code>policyID</code> policy as the primary policy, Expensify gives the employee the <code>user</code> role on that policy only. The employee keeps all other memberships and the requested role on them. Expensify lists the change in <code>roleAdjustments</code>. With <code>all_employees</code>, this applies to every employee. With <code>new_employees</code>, this applies only to an employee who is not a member of the <code>policyID</code> policy yet. With <code>none</code>, this rule does not apply. A dry run shows these changes.
</aside>

### Roles on other policies

One employee can have a different role on each policy. For example, an employee can be a `user` on their own policy and `approveOnly` on the policies where they only approve reports.

Use these four fields to set the role:

Field | Where | Sets the role for
----- | ----- | -----------------
`defaultAdditionalPolicyIDRole` | Job description | Every `additionalPolicyIDs` membership
`defaultCrossPolicyApproverRole` | Job description | Every approver that Expensify adds to another policy
`additionalPolicyIDsRole` | Employee row | The `additionalPolicyIDs` memberships of this employee. One role applies to all of them
`crossPolicyApproversRole` | Employee row | This employee, when Expensify adds them as an approver on another policy

Each field accepts the same values as `role`. These rules apply:

- **Precedence:** the field on the employee row wins. Then the default in the job description. Then the employee's `role`.
- **Not set:** a missing field, `null`, an empty string, and a string with only spaces all mean that the field is not set.
- **Invalid values:** an invalid value in the job description makes the job fail with a 400 response before any change. An invalid value on an employee row skips that employee. The reason is in `skippedEmployees`. Expensify never replaces an invalid value with another role.
- **The row of the approver decides:** if Alice and Carol both report to Bob, the `crossPolicyApproversRole` on Bob's row sets Bob's role on their policies. If Bob has no row in the request, for example when `isPartialData` is `true`, Bob gets `defaultCrossPolicyApproverRole`.
- **One role for each policy:** if an employee reaches the same policy in more than one way, the first way in this list decides: `policyID`, then `additionalPolicyIDs`, then automatic approver.
- **Every run syncs the role:** Expensify sets the role for new and for existing members. Expensify updates a member only when the role or another detail of the member is different in Expensify. If nothing is different, Expensify makes no update. A later run replaces a role that someone changed by hand in Expensify.
- **Protected accounts:** Expensify never changes the role of the owner of a policy on that policy. Expensify never changes the role of the account that runs the request, on any policy. Expensify does not protect a policy owner on the other policies. On the `policyID` policy, a `role` that is not `admin` for these accounts skips the row. The reason is in `skippedEmployees`. On the `additionalPolicyIDs` policies and on the policies where Expensify adds them as an approver, Expensify keeps the role `admin`. Expensify lists each of these memberships in `roleAdjustments` with `effectiveRole` set to `admin`. Expensify lists them in every run, but sends them only when another detail is different.

#### Policies that cannot take the role

- **Control-only role on a Collect policy:** Expensify gives the employee the `user` role on that policy only. This includes the `policyID` policy. The employee keeps the requested role on their other policies. Expensify lists the change in `roleAdjustments`.
- **Personal policy:** Expensify skips that membership and continues with the other policies of the employee. Expensify lists the skip in `skippedMemberships`.

Neither case stops the job.

#### Example

Policies `A` and `B` are Control policies. Policy `C` is a Collect policy.

Job description (other keys not shown):

```json
{
    "defaultCrossPolicyApproverRole": "approveOnly",
    "defaultAdditionalPolicyIDRole": "auditor"
}
```

Employee data:

```json
[
    {"employeeEmail": "bob@domain.com",   "managerEmail": "ceo@domain.com", "policyID": "A", "employeeID": "1", "role": "cardAdmin"},
    {"employeeEmail": "alice@domain.com", "managerEmail": "bob@domain.com", "policyID": "B", "employeeID": "2", "additionalPolicyIDs": ["C"], "additionalPolicyIDsRole": "user"},
    {"employeeEmail": "dana@domain.com",  "managerEmail": "bob@domain.com", "policyID": "A", "employeeID": "3", "additionalPolicyIDs": ["C"]}
]
```

Result:

Employee | Policy | Role | Why
-------- | ------ | ---- | ---
Bob | A | `cardAdmin` | `role`
Bob | B | `approveOnly` | Expensify added Bob as the approver of Alice. Bob's row has no `crossPolicyApproversRole`, so the job description default applies
Alice | C | `user` | `additionalPolicyIDsRole` on Alice's row
Dana | C | `user` | The job description default is `auditor`. `auditor` is a Control-only role and C is a Collect policy. Expensify lists the change in `roleAdjustments`

# Request format

> Request payload

> - Via URL

```json
{
    "type": "update",
    "dry-run" : false,
    "credentials": {
        "partnerUserID": "aa_api_domain_com",
        "partnerUserSecret": "xxx",
        "feedUrl": "https://somedomain.com/path/to/employeeData.json",
        "feedUser": "expensify",
        "feedPassword": "xxx"
    },
    "dataSource" : "download",
    "inputSettings": {
        "type": "employees",
        "entity": "generic"
    },
    "onFinish":[
        {"actionName": "email", "recipients":"admin1@domain.com,admin2@domain.com"}
    ]
}
```

```shell
curl -X POST 'https://integrations.expensify.com/Integration-Server/ExpensifyIntegrations' \
    -d 'requestJobDescription={
        "type": "update",
        "dry-run" : false,
        "credentials": {
            "partnerUserID": "aa_api_domain_com",
            "partnerUserSecret": "xxx",
            "feedUrl": "https://somedomain.com/path/to/employeeData.json",
            "feedUser": "expensify",
            "feedPassword": "xxx"
        },
        "dataSource" : "download",
        "inputSettings": {
            "type": "employees",
            "entity": "generic"
        },
        "onFinish":[
            {"actionName": "email", "recipients":"admin1@domain.com,admin2@domain.com"}
        ]
    }'
```

> - Directly in the request (parameter `data`)

```json
{
    "type": "update",
    "dry-run" : false,
    "credentials": {
        "partnerUserID": "aa_api_domain_com",
        "partnerUserSecret": "xxx"
    },
    "dataSource" : "request",
    "inputSettings": {
        "type": "employees",
        "entity": "generic"
    },
    "onFinish":[
        {"actionName": "email", "recipients":"admin1@domain.com,admin2@domain.com"}
    ]
}
```

```shell
curl -X POST 'https://integrations.expensify.com/Integration-Server/ExpensifyIntegrations' \
    -d 'requestJobDescription={
        "type": "update",
        "dry-run" : false,
        "credentials": {
            "partnerUserID": "aa_api_domain_com",
            "partnerUserSecret": "xxx"
        },
        "dataSource" : "request",
        "inputSettings": {
            "type": "employees",
            "entity": "generic"
        },
        "onFinish":[
            {"actionName": "email", "recipients":"admin1@domain.com,admin2@domain.com"}
        ]
    }' \
    --data-urlencode 'data@myEmployeeData.json'
```

> - Via SFTP

```json
{
    "type": "update",
    "dry-run" : false,
    "credentials": {
        "partnerUserID": "aa_api_domain_com",
        "partnerUserSecret": "xxx",
        "sftp": {
            "host": "sftp.domain.com",
            "login": "expensify",
            "password": "[xxx]",
            "port": 22,
            "filename": "/path/to/employeeFile.json"
        }
    },
    "dataSource" : "sftp",
    "inputSettings": {
        "type": "employees",
        "entity": "generic"
    },
    "onFinish":[
        {"actionName": "email", "recipients":"admin1@domain.com,admin2@domain.com"}
    ]
}
```

```shell
curl -X POST 'https://integrations.expensify.com/Integration-Server/ExpensifyIntegrations' \
    -d 'requestJobDescription={
        "type": "update",
        "dry-run" : false,
        "credentials": {
            "partnerUserID": "aa_api_domain_com",
            "partnerUserSecret": "xxx",
            "sftp": {
                "host": "sftp.domain.com",
                "login": "expensify",
                "password": "[xxx]",
                "port": 22,
                "filename": "/path/to/employeeFile.json"
            }
        },
        "dataSource" : "sftp",
        "inputSettings": {
            "type": "employees",
            "entity": "generic"
        },
        "onFinish":[
            {"actionName": "email", "recipients":"admin1@domain.com,admin2@domain.com"}
        ]
    }'
```

The API call should be made to the regular endpoint `https://integrations.expensify.com/Integration-Server/ExpensifyIntegrations`. There are three ways to pass the employee data:

- Directly as a parameter of the request
- As a URL, that Expensify will load the data from (using Basic Authentication)
- Hosted on a SFTP server, that Expensify will load the data from

### `requestJobDescription` format

Name | Format | Valid values | Description
--------- | --------- | --------- | ---------
type | String | `update` | |
credentials | JSON object | | Contains your Expensify [API credentials](../#authentication), and information to access the feed by URL if needed.
dataSource | String | `download`, `request`, or `sftp` | Dictates how Expensify should retrieve your employee feed.
inputSettings | JSON object | See `inputSettings` below. |
**Optional elements** |
dry-run | Boolean | true, false | If set to true, employees will not actually be provisioned or updated. Use this for development. |
onFinish | JSON array | See onFinish | You can configure the `recipients` list of email addresses that should receive a summary email of the changes made by the API.
setEmployeePrimaryPolicy | String | `none` (default), `new_employees`, `all_employees` | `none`: we will never update an employee's primary policy.<br>`new_employees`: we will set an employee's primary policy to the `policyID` parameter if they were not a member of that policy yet.<br>`all_employees`: we will update the primary policy for every employee.
shouldFixApprovalChains | Boolean | `true` (default), `false` | Dictates whether Expensify will automatically invite managers (`managerEmail`), managers’ managers, and so on to policies where they approve reports, if it is not their primary policy.
shouldSkipNotificationEmail | Boolean | `true`, `false` (default) | If set to `true`, employees who get invited to a policy will not receive an email.
fixFirstLevelManagersOnly | Boolean | `true`, `false` (default) | Only relevant when `shouldFixApprovalChains` is `true`. When set to `true`, Expensify will only invite **direct** (first-level) managers to policies — it will not walk further up the approval chain. Any newly-invited manager whose own manager is not on the policy will have their `submitsTo` set to the policy's default approver instead.
isPartialData | Boolean | `true`, `false` (default) | Set to `true` when a request contains only some of your employees, for example when you send each change as it happens. Expensify will then add each employee's managers (`managerEmail` and `approvesTo`) to the employee's policy, even if the managers' own records aren't in the request. Only applies when `shouldFixApprovalChains` is `true`
defaultAdditionalPolicyIDRole | String | `user`, `auditor`, `admin`, `cardAdmin`, `paymentsAdmin`, `peopleAdmin`, `approveOnly`, `guest` | The role of every employee in their `additionalPolicyIDs` policies, when the employee has no `additionalPolicyIDsRole`. If not set, the employee's `role` applies. An invalid value makes the job fail with a 400 response before any change.<br/><i>See [Roles on other policies](#roles-on-other-policies) below</i>.
defaultCrossPolicyApproverRole | String | `user`, `auditor`, `admin`, `cardAdmin`, `paymentsAdmin`, `peopleAdmin`, `approveOnly`, `guest` | The role of every approver that Expensify adds to another policy, when the approver has no `crossPolicyApproversRole`. If not set, the approver's `role` applies. `approveOnly` is the role with the fewest permissions for this use. An invalid value makes the job fail with a 400 response before any change. Only applies when `shouldFixApprovalChains` is `true`.<br/><i>See [Roles on other policies](#roles-on-other-policies) below</i>.

- `inputSettings`

Name | Format | Valid values | Description
--------- | --------- | --------- | ---------
type | String | `employees` |
entity | String |  | Should always be set to `generic`.

# Response format

```json
{
    "responseCode": 200,
    "dry-run": false,
    "updatedEmployeesCount": 3,
    "diff": {
        "diffToAdd": {
            "0123456789ABCDEF": [
                "employee1@domain.com",
                "employee2@domain.com"
            ],
            "ABCDEF0123456789": [
                "employee3@domain.com"
            ]
        },
        "diffToRemove": {
            "B1C7903C636F4A51": [
                "terminatedEmployee@domain.com"
            ]
        }
    },
    "securityGroupEmployeesMap": {
        "407184": [
            "employee1@domain.com",
            "employee2@domain.com"
        ],
        "830936": [
            "employee3@domain.com"
        ]
    },
    "skippedEmployees": [
        {
            "email": "employee6@domain.com",
            "reason": "No policy found for 'Marketing'"
        },
        {
            "email": "employee7@domain.com",
            "reason": "Invalid manager email address 'manager@domain '"
        }
    ],
    "roleAdjustments": [
        {
            "email": "dana@domain.com",
            "policyID": "C",
            "requestedRole": "auditor",
            "effectiveRole": "user",
            "reason": "The 'auditor' role is only available on Control workspaces"
        }
    ],
    "skippedMemberships": [
        {
            "email": "employee8@domain.com",
            "policyID": "D",
            "reason": "The workspace is a personal workspace"
        }
    ]
}
```

#### Response codes

Response code | Meaning
----- | -----
200 | Success
410 | Invalid input data, e.g. employee data is missing
500 | Other

#### Response data

Key | Meaning
----- | -----
`dry-run` | Whether the job was run in dry-run mode, meaning employee data was not actually updated in Expensify
`updatedEmployeesCount` | Number of employees that were or would have been updated, depending on if the job was run in dry-run mode
`diff`, `diffToAdd`, `diffToRemove` | Email addresses of employees that were or would have been invited or removed from policies, grouped by policy IDs
`securityGroupEmployeesMap` | Email addresses of employees that were or would have been assigned to Domain Groups, grouped by domain group IDs
`skippedEmployees` | List of employees that could not be updated, with a reason why
`roleAdjustments` | List of memberships where Expensify used another role than the requested one. The reason is one of: the policy cannot take the role, the member is a protected policy owner or the account that runs the request (`effectiveRole` is `admin`), or Expensify refused the `approveOnly` role for the member (`effectiveRole` is `user`). Each item has `email`, `policyID`, `requestedRole`, `effectiveRole`, and `reason`. Expensify always returns this key. The list is empty when there is nothing to report. It is part of every response, including dry runs
`skippedMemberships` | List of memberships that Expensify skipped, for example because the policy is a personal policy. Each item has `email`, `policyID`, and `reason`. Expensify always returns this key. The list is empty when there is nothing to report. It is part of every response, including dry runs

The summary email sent to the `onFinish` recipients has the same information. It has the sections "The following roles were changed:" for `roleAdjustments` and "The following workspace memberships were skipped:" for `skippedMemberships`.
