# Tasky | Project & Task Management

**A Power Apps project for keeping track of projects and tasks in one place.**

![Power Apps](https://img.shields.io/badge/Power%20Apps-742774?style=for-the-badge&logo=powerapps&logoColor=white) ![SharePoint](https://img.shields.io/badge/SharePoint%20Online-008272?style=for-the-badge) ![Power Fx](https://img.shields.io/badge/Power%20Fx-742774?style=for-the-badge) ![Microsoft 365](https://img.shields.io/badge/Microsoft%20365-D83B01?style=for-the-badge) ![Status](https://img.shields.io/badge/Status-Archived%20prototype-64748b?style=for-the-badge)

## Overview

I built Tasky to keep projects and their tasks in one place instead of tracking them in separate spreadsheets. You can assign tasks, set due dates and priorities, and see what is in progress or completed. I used SharePoint lists to store the data and Power Fx to handle filtering, navigation and forms.

This was a hands-on project to learn Power Platform. The sample data is fictional, and the app is not currently hosted.

## Contents

- [Features](#features)
- [Architecture](#architecture)
- [Data model](#data-model)
- [Application design](#application-design)
- [Screenshots](#screenshots)
- [Implementation highlights](#implementation-highlights)
- [Reproduce the application](#reproduce-the-application)
- [What I would improve](#what-i-would-improve)
- [Repository layout](#repository-layout)
- [Acknowledgments](#acknowledgments)

## Features

| Capability | Implementation |
|---|---|
| Project overview | Home gallery backed by the Projects list |
| Task board | Dynamic columns for SharePoint task status choices |
| Project board | Dynamic columns for project status choices |
| Record management | Create, edit and delete records using forms and confirmation components |
| Task association | Numeric Project ID linking tasks to a project |
| Work prioritization | Low, Medium, High and Critical task priorities |
| User context | Office 365 Users connector and profile information |
| Reusable interface | Header, navigation, create popup and delete popup |

## Architecture

```mermaid
flowchart LR
    U[Application user] --> A
    subgraph A[Power Apps canvas application]
        H[Home gallery]
        P[Project board]
        T[Task board]
        F[Create and edit forms]
        C[Reusable components]
        X[Power Fx logic]
        H --> X
        P --> F
        T --> F
        C --> F
        F --> X
    end
    X <-->|SharePoint connector| S[(Projects list)]
    X <-->|SharePoint connector| Q[(Tasks list)]
    C -->|Office 365 Users connector| O[User profile]
    S -. Project ID .-> Q
```

I kept the architecture simple: the canvas app talks directly to SharePoint, so there is no separate API or SQL database. The Office 365 Users connector provides user profile information.

## Data model

```mermaid
erDiagram
    PROJECTS ||--o{ TASKS : associates
    PROJECTS {
        int ID PK
        string Title
        string Description
        date StartDate
        date EndDate
        string Status
        string AssignedTo
    }
    TASKS {
        int ID PK
        int ProjectID FK
        string Title
        string Description
        date StartDate
        date EndDate
        date DueDate
        string Status
        string Priority
        string AssignedTo
    }
```

I link tasks to projects using a numeric Project ID. SharePoint does not enforce this relationship as a foreign key. Person and Choice fields are represented as strings in the diagram for readability.

| List | Status values |
|---|---|
| Projects | In Progress, Completed |
| Tasks | To Do, In Progress, Completed, Ready for QA |

See [list schema](docs/sharepoint-schema.md) and the [Excel dataset](sharepoint/data.xlsx) and SharePoint list exports ([Projects](sharepoint/Projects.csv), [Tasks](sharepoint/Tasks.csv)). The smaller CSV examples in [`data/`](data/) are useful for testing.

## Application design

| Screen | Responsibility |
|---|---|
| Home | Browse project records |
| My Tasks | Group tasks by status and open selected records |
| My Projects | Group projects by status and open selected records |
| Task Form | Capture task attributes, association and assignment |
| Project Form | Manage project attributes and display related tasks ordered by due date |

I created four reusable components so I would not have to repeat navigation and popup logic on every screen. Both boards group records by status, not by assignee.

## Screenshots

### Component Create

![component-create](screenshots/component-create.png)

### Component Delete

![component-delete](screenshots/component-delete.png)

### Screen Home

![screen-home](screenshots/screen-home.png)

### Screen Project Edit

![screen-project-edit](screenshots/screen-project-edit.png)

### Screen Project Form

![screen-project-form](screenshots/screen-project-form.png)

### Screen Projects

![screen-projects](screenshots/screen-projects.png)

### Screen Task Edit

![screen-task-edit](screenshots/screen-task-edit.png)

### Screen Task Form

![screen-task-form](screenshots/screen-task-form.png)

### Screen Tasks

![screen-tasks](screenshots/screen-tasks.png)

### List Projects

![list-projects](sharepoint/list-projects.png)

### List Tasks 1

![list-tasks-1](sharepoint/list-tasks-1.png)

### List Tasks2

![list-tasks2](sharepoint/list-tasks2.png)

## Implementation highlights

### Dynamic status boards

I configure the outer gallery with `Choices(Tasks.Status)` and the nested gallery with:

```powerfx
Filter(Tasks, Status.Value = ThisItem.Value)
```

This way, I do not have to hard-code each status column. Priority is a separate field.

### Project-to-task navigation

```powerfx
SortByColumns(
    Filter(Tasks, 'Project ID' = varProject.ID, 'Project ID' <> Blank()),
    "DueDate", SortOrder.Descending
)
```

The selected project provides the context for retrieving child tasks. Selecting a task stores the record in `varTask` and navigates to its form.

### Form lifecycle

```mermaid
flowchart TD
    A[Create or select record] --> B[Task or project form]
    B --> C{User action}
    C -->|Save| D[SubmitForm]
    D --> E{Submission succeeds?}
    E -->|Yes| F[Clear selected record and notify]
    E -->|No| G[Remain on form]
    C -->|Cancel| H[Reset form and clear selection]
    F --> I[Return to previous screen]
    H --> I
```

When a form saves successfully, I clear the selected record, go back and show a notification. I still want to add better error messages for failed saves.

See [Power Fx examples](powerfx/formulas.md) for the control formulas.

## Reproduce the application

1. Obtain access to a Power Apps environment and a SharePoint Online site with appropriate permissions.
2. Create Projects and Tasks lists using the [schema guide](docs/sharepoint-schema.md).
3. Add synthetic project records first; use their generated SharePoint IDs when creating associated tasks. CSV IDs are illustrative and may not match generated IDs.
4. Create a canvas app and connect both lists and the Office 365 Users connector.
5. Create the five screens and four reusable components described above; apply the example formulas to their corresponding properties.
6. Bind form data sources, fields, selected records and form modes. Configure success and failure handling.
7. Test creation, editing, cancellation, status changes, task association and deletion with a non-production account before publishing.

I also provide the [native canvas app export](app/tasky-export_20260718163711.zip). Import the package in Power Apps, remap connections to your own SharePoint lists and Office 365 Users connection, then test before publishing. The manual steps above are an alternative.

## What I would improve

| Area | Current design / recommended next step |
|---|---|
| Data integrity | Numeric association is simple but does not enforce referential integrity. Validate parent existence and define deletion behavior. |
| Scalability | Check delegation warnings for gallery formulas; index frequently filtered SharePoint columns and test with larger lists. |
| Security | Configure SharePoint permissions and app sharing independently; UI filtering is not an authorization boundary. |
| Reliability | Add explicit OnFailure notifications, date validation and safeguards against stale form state. |
| Lifecycle | Save a project before creating its child tasks; prevent orphaned tasks when deleting projects. |
| Maintainability | Consider environment-specific connection references and solution-aware deployment for future iterations. |

These are the things I would work on next before using the app in production.

## Repository layout

```text
tasky-powerapps-project-management/
├── README.md
├── app/
│   └── tasky-export_20260718163711.zip
├── screenshots/
├── docs/
│   └── sharepoint-schema.md
├── data/
│   ├── projects.csv
│   └── tasks.csv
├── sharepoint/
│   ├── data.xlsx
│   ├── Projects.csv
│   ├── Tasks.csv
│   └── list screenshots (3 PNG files)
├── powerfx/
│   └── formulas.md
└── .gitignore
```

## Acknowledgments

- [Original video tutorial](https://www.youtube.com/watch?v=iNaxJ0PJ4Dw) — learning reference for this implementation.
- [Microsoft Power Apps documentation](https://learn.microsoft.com/en-us/power-apps/)
- [Power Fx documentation](https://learn.microsoft.com/en-us/power-platform/power-fx/)
