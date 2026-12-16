# Power Fx implementation reference

Here are the Power Fx formulas for the app. Each snippet goes into the relevant control property in Power Apps Studio.

## Task board — gallery Items
```powerfx
Choices(Tasks.Status)
```
```powerfx
Filter(Tasks, Status.Value = ThisItem.Value)
```
## Project board — gallery Items
```powerfx
Choices(Projects.Status)
```
```powerfx
Filter(Projects, Status.Value = ThisItem.Value)
```
## Task selection — OnSelect
```powerfx
Set(varTask, ThisItem); Navigate('Task Form', ScreenTransition.Fade)
```
## Project selection — OnSelect
```powerfx
Set(varProject, ThisItem); Navigate('Project Form', ScreenTransition.Fade)
```
## Related tasks — Items
```powerfx
SortByColumns(Filter(Tasks, 'Project ID' = varProject.ID, 'Project ID' <> Blank()), "DueDate", SortOrder.Descending)
```
## Create task — OnSelect
```powerfx
Navigate('Task Form', ScreenTransition.Fade); NewForm(Form1); Set(varPopupAdd, false);
```
## Task save — OnSelect and form OnSuccess, respectively
```powerfx
SubmitForm(Form1)
```
```powerfx
Set(varTask, Blank()); Back(); Notify("Task saved", NotificationType.Success)
```
## Project save — OnSelect and form OnSuccess, respectively
```powerfx
SubmitForm(Form1_1)
```
```powerfx
Set(varProject, Blank()); Back(); Notify("Project saved", NotificationType.Success)
```
## Delete confirmation
```powerfx
If(!IsBlank(varTask), Remove(Tasks, varTask), Remove(Projects, varProject));
Set(varTask, Blank()); Set(varProject, Blank()); Set(varPopupDelete, false); Back();
```
Deleting a project does not currently delete its tasks. I would also add error handling for failed delete requests.
