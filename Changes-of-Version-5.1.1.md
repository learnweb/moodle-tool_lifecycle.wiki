# Version 5.1.1 (v5.1-r2, 2026-01-27)

## Add new lifecycle step 'deletebackup'

From now on there are three ways to get rid of old backup files:

1. If you have to differentiate which courses' backups should be deleted and which not you can create a workflow and use the new step 'deletebackup' to automatically delete the backups of selected courses that reach a defined age.

<img src="http://v2202406227872275308.bestsrv.de/images/DeleteBackupsStep.png" width="70%" height="70%" alt="New step delete backups" style="border:1px solid black;">

2. If you dont have to differentiate which courses' backups should be deleted you can activate the deletion of all backups that reach a certain age by setting the lifecycle admin setting to the number of days the backup file creation days lays in the past. The you have to activate the scheduled task 'lifecycle_cleanup_task' in site administration/server/scheduled task.

<img src="http://v2202406227872275308.bestsrv.de/images/SettingCleanupTask.png" width="70%" height="70%" alt="Add number of days to activate the cleanup task for backup files" style="border:1px solid black;">

***
<img src="http://v2202406227872275308.bestsrv.de/images/ActivateCleanupTask.png" width="70%" height="70%" alt="Activate the cleanup_task in the site administration" style="border:1px solid black;">

3. If you plan to delete lifecycle course backup files from time to time manually you use the new date filter of the coursebackups page (published with lifecycle version 5.1).

<img src="http://v2202406227872275308.bestsrv.de/images/FilterBulkDeleteBackups.png.png" width="70%" height="70%" alt="Use the course backups page to delete backups manually" style="border:1px solid black;">

## Workflowoverview: Add a dropdown to switch to a different workflow

If you are in the details view of a workflow you can jump to any other workflow directly by selecting its entry in the new select field.

<img src="http://v2202406227872275308.bestsrv.de/images/SwitchWorkflow.png" width="70%" height="70%" alt="Switch to another workflow" style="border:1px solid black;">

## 3 new features to prepare the new 'Lifecycle Showcase Moodle' for exchanging workflows

### A new field "description" in the workflow table

<img src="http://v2202406227872275308.bestsrv.de/images/Workflowbeschreibung.png" width="70%" height="70%" alt="New workflow field description" style="border:1px solid black;">

### Icons for all lifecycle subplugintypes

<img src="http://v2202406227872275308.bestsrv.de/images/SubpluginIcons.png" width="70%" height="70%" alt="Icons for all lifecycle subplugins" style="border:1px solid black;">

### The new page 'showcase'

Here all showcases are presented in a nice card design. Users can upload and download workflows here.

<img src="http://v2202406227872275308.bestsrv.de/images/Showcase.png" width="70%" height="70%" alt="A new page showcase for finding and exchanging workflows" style="border:1px solid black;">

