<div align="center">

# Sales & CRM Management System

### From scattered spreadsheets to a connected sales pipeline.

Register leads, track every stage, get alerted before follow-ups slip, and give managers a dashboard that answers real questions.

![Power Apps](https://img.shields.io/badge/Power_Apps-742774?style=flat-square&logo=powerapps&logoColor=white)
![SharePoint](https://img.shields.io/badge/SharePoint-0078D4?style=flat-square&logo=microsoftsharepoint&logoColor=white)
![Power Automate](https://img.shields.io/badge/Power_Automate-0066FF?style=flat-square&logo=powerautomate&logoColor=white)
![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=flat-square&logo=powerbi&logoColor=black)

<br>

<img src="screenshots/12-dashboard-overview.png" alt="Sales CRM dashboard" width="900">

</div>

---

## The Problem

Leads live in spreadsheets and inboxes. Nobody knows which follow-up is late, why deals are lost, or where the pipeline is stuck. Managers find out after the quarter is over.

## The Solution

One system built end to end on the Microsoft Power Platform:

| | Layer | What it does |
| :--- | :--- | :--- |
| **1** | **SharePoint** | One source of truth for leads, activities, and status history, with role-based access |
| **2** | **Power Apps** | A simple app where the team adds leads, logs calls, and moves deals forward |
| **3** | **Power Automate** | Sends emails on new leads, status changes, and overdue follow-ups |
| **4** | **Power BI** | A dashboard with KPIs, the conversion funnel, and stage-by-stage insight |

```mermaid
flowchart LR
    A[Power Apps] --> B[(SharePoint Lists)]
    B --> C[Power Automate]
    C --> D[Email alerts]
    B --> E[Power BI]
```

---

## What the Dashboard Answers

A dashboard should answer questions, not just show charts.

| Manager's question | Where to look |
| :--- | :--- |
| How is the pipeline performing? | KPI cards: Total Leads, Win Rate, Won Revenue, Pipeline Value |
| Where do we lose people? | Conversion funnel |
| Which channel brings the best leads? | Leads by source |
| Is revenue growing? | Won deals per month |
| Where do deals get stuck? | Average days in each stage |
| Why do we lose deals? | Loss reasons |
| Who needs a call today? | Follow-up list with overdue leads |

<table>
  <tr>
    <td width="50%"><img src="screenshots/12-dashboard-overview.png" alt="Overview page"></td>
    <td width="50%"><img src="screenshots/13-dashboard-pipeline.png" alt="Pipeline page"></td>
  </tr>
  <tr>
    <td align="center"><b>Overview</b></td>
    <td align="center"><b>Pipeline & Follow-up</b></td>
  </tr>
</table>

### Custom filter panel

A **Filters** button opens a panel with Source and Status slicers, **Close** returns to the filtered view, and **Reset** clears everything. Built with bookmarks and the selection pane, and synced across both pages.

<div align="center">
<img src="screenshots/14-dashboard-filters.png" alt="Filter panel" width="800">
</div>

---

## The App

A canvas app that takes about a minute to learn.

<table>
  <tr>
    <td><img src="screenshots/03-app-home.png" alt="Leads"></td>
    <td><img src="screenshots/04-app-add-lead.png" alt="Add lead"></td>
  </tr>
  <tr>
    <td><img src="screenshots/05-app-lead-details.png" alt="Lead details"></td>
    <td><img src="screenshots/06-app-update-status.png" alt="Update status"></td>
  </tr>
</table>

- Status changes are saved to the lead **and** logged in the history in one action
- A lead cannot be marked **Lost** without a loss reason
- The owner is filled in automatically from the signed-in user
- Overdue follow-ups are flagged right in the list

---

## Automation

| Flow | Trigger | Result |
| :--- | :--- | :--- |
| **New lead** | A lead is created | Email with the lead details |
| **Status change** | A status is updated | Email with the old and new status |
| **Overdue digest** | Every day on a schedule | One email listing every open lead past its follow-up date |

<table>
  <tr>
    <td><img src="screenshots/10-email-new-lead.png" alt="New lead email"></td>
    <td><img src="screenshots/11-email-overdue.png" alt="Overdue email"></td>
  </tr>
</table>

<details>
<summary>View the flows</summary>
<br>

![New lead flow](screenshots/07-flow-new-lead.png)
![Status change flow](screenshots/08-flow-status-change.png)
![Overdue flow](screenshots/09-flow-overdue.png)

</details>

---

## Data Model

![SharePoint lists](screenshots/01-sharepoint-lists.png)

| List | Purpose | Key columns |
| :--- | :--- | :--- |
| **Leads** | One row per lead | Company, Source, Status, DealValue, NextFollowUp, LostReason, Owner |
| **Activities** | Calls, emails, meetings | Lead, type, date, notes |
| **StatusHistory** | One row per status change | Lead, old status, new status, changed by, date |

![Leads list with overdue formatting](screenshots/02-leads-list-formatting.png)

**Design decisions**

- Funnel stages count the stages a lead has **reached**, not its current status, so a Won lead still counts as Qualified.
- `Lost` is treated as an exit from the pipeline, not a stage.
- History stores **changes only**, which keeps it small and makes time-in-stage measurable.

```DAX
Win Rate = DIVIDE ( [Won Leads], [Won Leads] + [Lost Leads] )
```

---

## SharePoint Configuration

### Permissions

Two SharePoint groups control who sees what.

| Group | Permission level | What they see |
| :--- | :--- | :--- |
| **Sales Reps** | Contribute | Only the leads they created |
| **Sales Managers** | Edit | All leads |

On the `Leads` list (**Advanced settings**):

| Setting | Value |
| :--- | :--- |
| Read access | Read items that were created by the user |
| Create and Edit access | Create items and edit items that were created by the user |

Access is based on the **Created By** column, not on `AssignedTo`.

<table>
  <tr>
    <td><img src="screenshots/15-permissions-groups.png" alt="SharePoint groups"></td>
    <td><img src="screenshots/16-permissions-list-settings.png" alt="List permission settings"></td>
  </tr>
</table>

### JSON column formatting

Applied to two columns in `Leads`.

| Column | Formatting |
| :--- | :--- |
| **Status** | Colored badge: `Won` green, `Lost` red, `Qualified` yellow, `Contacted` blue, `New` gray |
| **NextFollowUp** | Overdue dates show a warning icon in bold red. Empty cells show no warning |

> **Issue solved:** an empty date cell is read as `0` (the year 1970), so every blank follow-up looked overdue. Adding the condition `Number(@currentField) > 0` fixed it.

### SharePoint REST API

The `Leads` list was tested through the REST API from the browser console.

```
/sites/SalesCRM/_api/web/lists/getbytitle('Leads')/items
```

| Operation | What was done | Result |
| :--- | :--- | :---: |
| `GET` | Read the Leads with `Won` status, using `$select` and `$filter` | Returned the matching leads |
| `POST` | Added a test lead | `201`, row appeared with the formatting applied |
| `DELETE` | Removed the test lead | `200` |

<table>
  <tr>
    <td align="center"><b>GET</b><br><img src="screenshots/17-rest-get.png" alt="GET"></td>
    <td align="center"><b>POST</b><br><img src="screenshots/18-rest-post.png" alt="POST"></td>
  </tr>
  <tr>
    <td align="center"><b>List after POST</b><br><img src="screenshots/19-rest-after-post.png" alt="List after POST"></td>
    <td align="center"><b>DELETE</b><br><img src="screenshots/20-rest-delete.png" alt="DELETE"></td>
  </tr>
</table>

---

## Skills Demonstrated

| Area | What was done |
| :--- | :--- |
| **Power Apps** | Forms, variables, `Patch`, validation, person and choice fields |
| **SharePoint** | Lists, lookups, required fields, groups and item-level permissions, JSON column formatting, REST API (`GET`, `POST`, `DELETE`, `$select`, `$filter`) |
| **Power Automate** | Triggers, scheduled flows, OData filters, HTML email tables |
| **Power BI** | Power Query, date table, relationships, DAX measures, theme, bookmarks, scheduled refresh |
| **Analytics design** | Questions first, charts second, one consistent style |

---

## Testing

| Scenario | Expected result |
| :--- | :--- |
| Add a lead | Appears in SharePoint, new-lead email arrives |
| Change status | History row added, status email arrives |
| Mark Lost without a reason | The app blocks the change |
| Past follow-up date on an open lead | Turns red, appears in the overdue email |
| Empty follow-up date | No overdue warning |
| REST `POST` and `DELETE` on the list | Row created (`201`) and removed (`200`) |
| Refresh the report | New data appears in the dashboard |
| Filter, then Reset | Numbers change, then return to the original values |

---

## Roadmap

- Performance views per salesperson
- Teams notifications in addition to email
