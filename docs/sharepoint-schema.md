# SharePoint list schema

Derived from the original list schema exports. Create lists with the following display names and types. SharePoint generates ID automatically. Text fields in the original export allow up to 255 characters.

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

The CSV examples are newly created synthetic records, not original exports. Person fields are omitted; assign users manually. Verify internal column names in your environment before applying formulas.
