# SharePoint list schema

I set up two SharePoint lists. SharePoint generates the ID automatically, and single-line text fields can hold up to 255 characters.

| Projects field | Type | Choices / notes |
|---|---|---|
| ID | Built-in ID | Generated |
| Title | Single line of text | Project name |
| Description | Single line of text | Description |
| Start Date | Date | Date only |
| End Date | Date | Date only |
| Status | Choice | In Progress; Completed |
| Assigned To | Person | Select a user in your tenant |

| Tasks field | Type | Choices / notes |
|---|---|---|
| ID | Built-in ID | Generated |
| Title | Single line of text | Task name |
| Project ID | Number | Zero decimal places; logical parent ID |
| Description | Single line of text | Description |
| Start Date | Date | Date only |
| End Date | Date | Date only |
| Due Date | Date | Date only |
| Status | Choice | To Do; In Progress; Completed; Ready for QA |
| Priority | Choice | Low; Medium; High; Critical |
| Assigned To | Person | Select a user in your tenant |

I use synthetic CSV records for demonstration and assign person fields manually. Verify internal column names in your environment before applying formulas.
