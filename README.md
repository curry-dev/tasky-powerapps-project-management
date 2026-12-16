# Tasky | Project & Task Management

**A low-code workspace for organizing projects, tracking work and managing task lifecycles with Microsoft Power Platform.**

![Power Apps](https://img.shields.io/badge/Power%20Apps-742774?style=for-the-badge&logo=powerapps&logoColor=white) ![SharePoint](https://img.shields.io/badge/SharePoint%20Online-008272?style=for-the-badge) ![Power Fx](https://img.shields.io/badge/Power%20Fx-742774?style=for-the-badge) ![Microsoft 365](https://img.shields.io/badge/Microsoft%20365-D83B01?style=for-the-badge) ![Status](https://img.shields.io/badge/Status-Archived%20prototype-64748b?style=for-the-badge)

## Overview

Tasky is a Microsoft Power Apps canvas application that brings project records and their associated tasks into a single workspace. Instead of maintaining disconnected spreadsheets, users can browse status-based boards, assign work, manage dates and priorities, and navigate from a project to its child tasks. SharePoint Online provides persistence while Power Fx handles navigation, filtering, form submission and application state.

This repository documents a tutorial-based implementation. The original application export is retained privately; the public edition contains source-derived formula examples, architecture documentation and synthetic sample data. A live deployment is not included.

## Contents

- [Capabilities](#capabilities)
- [Architecture](#architecture)
- [Data model](#data-model)
- [Application design](#application-design)
- [Implementation highlights](#implementation-highlights)
- [Reproduce the application](#reproduce-the-application)
- [Engineering considerations](#engineering-considerations)
- [Repository layout](#repository-layout)
- [Acknowledgments](#acknowledgments)

## Capabilities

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

The canvas app is both the presentation layer and application logic layer. There is no separate custom API or SQL database in the original implementation. SharePoint supplies list storage and person/choice fields; the Office 365 Users connector supplies user context.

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

The diagram describes the intended logical relationship, not an enforced database foreign key. The original Project ID column is a SharePoint Number field. Person and Choice fields are represented as strings in the diagram for readability.

| List | Status values |
|---|---|
| Projects | In Progress, Completed |
| Tasks | To Do, In Progress, Completed, Ready for QA |

See [list schema](docs/sharepoint-schema.md) and the synthetic CSV examples in [`data/`](data/).

## Application design

| Screen | Responsibility |
|---|---|
| Home | Browse project records |
| My Tasks | Group tasks by status and open selected records |
| My Projects | Group projects by status and open selected records |
| Task Form | Capture task attributes, association and assignment |
| Project Form | Manage project attributes and display related tasks ordered by due date |

The four reusable components separate navigation and popup interactions from screen-specific logic. The screen names My Tasks and My Projects do not imply user-level filtering: the preserved gallery formulas filter by status, not by assignee.

## Implementation highlights

### Dynamic status boards

The outer gallery uses `Choices(Tasks.Status)` and the nested gallery uses:

```powerfx
Filter(Tasks, Status.Value = ThisItem.Value)
```

This avoids hard-coding the status columns in the UI. Priority remains a separate field.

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

The preserved OnSuccess formulas clear selection, navigate back and show a success notification. Explicit failure messaging is a recommended enhancement, not a verified feature.

See [Power Fx examples](powerfx/formulas.md) for source-derived formulas.

## Reproduce the application

1. Obtain access to a Power Apps environment and a SharePoint Online site with appropriate permissions.
2. Create Projects and Tasks lists using the [schema guide](docs/sharepoint-schema.md).
3. Add synthetic project records first; use their generated SharePoint IDs when creating associated tasks. CSV IDs are illustrative and may not match generated IDs.
4. Create a canvas app and connect both lists and the Office 365 Users connector.
5. Create the five screens and four reusable components described above; apply the example formulas to their corresponding properties.
6. Bind form data sources, fields, selected records and form modes. Configure success and failure handling.
7. Test creation, editing, cancellation, status changes, task association and deletion with a non-production account before publishing.

This is a manual reconstruction guide, not an automated deployment or a tested import package.

## Engineering considerations

| Area | Current design / recommended next step |
|---|---|
| Data integrity | Numeric association is simple but does not enforce referential integrity. Validate parent existence and define deletion behavior. |
| Scalability | Check delegation warnings for gallery formulas; index frequently filtered SharePoint columns and test with larger lists. |
| Security | Configure SharePoint permissions and app sharing independently; UI filtering is not an authorization boundary. |
| Reliability | Add explicit OnFailure notifications, date validation and safeguards against stale form state. |
| Lifecycle | Save a project before creating its child tasks; prevent orphaned tasks when deleting projects. |
| Maintainability | Consider environment-specific connection references and solution-aware deployment for future iterations. |

These are proposed improvements, not claims of production deployment or measured performance.

## Repository layout

```text
tasky-powerapps-project-management/
├── README.md
├── docs/
│   └── sharepoint-schema.md
├── data/
│   ├── projects.csv
│   └── tasks.csv
├── powerfx/
│   └── formulas.md
└── .gitignore
```

## Acknowledgments

- [Original video tutorial](https://www.youtube.com/watch?v=iNaxJ0PJ4Dw) — learning reference for this implementation.
- [Microsoft Power Apps documentation](https://learn.microsoft.com/en-us/power-apps/)
- [Power Fx documentation](https://learn.microsoft.com/en-us/power-platform/power-fx/)

The public documentation is based on the preserved application export and project notes. No license is asserted for third-party tutorial material.
