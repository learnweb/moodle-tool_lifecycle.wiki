# Lifecycle Version 4.5.4 and 4.5.5 ----> WIP


## Version 4.5.5 (v4.5-r6, 2025-09-14)

### Introduce a step option to define an individual target step in case of rollback (issue #213)
Now it's possible to define for every workflow step another step from which the process in case of a rollback delay run off shall start the process for the course again.

### Introduce new lib function check_course_code to force using function check_course for every course candidate (issue #243)
### New lib function multiple_use() makes a trigger type choosable for a single workflow n-times
### EXPERIMENTAL: Trigger selection sql - conjunction(AND) and disjunction(OR) now possible (workflow option)
### Display trigger counting partial as tooltip; show courses already part of the workflow process or the process errors
### Provide possibility to delete invalid/outdated process error entries
### Workflowoverview: place new link to run lifecycle task in timetrigger row
### Lifecycle Task: trace course processing as well, Trigger categories: improve cat listing in frozen edit form


### Workflowoverview Course selection: show run-link only when workflow is active
### Display error time in errors table
### Fix missing course error when aborting processes after course deletion
### Refactor last access trigger: no single course ids in sql (issue #243)
### Subplugins both ways of describing following MDL-83705 (issue #249)
### Workflows with triggers which have more than 65.535 paramaters throw an error (issue #243)
### Workflowoverview: show also '0' courses in exclude trigger. Make instancenames in supplugin form of active workflows static
### proceed, rollback event: take course context when context is missing
### Fix trigger customfielddelay's missing field error message
### Delete all delays: show amount of delays that would be deleted next to button
### Workflowoverview: exclude trigger: show excluded 0 as well
### processor.php: restore version 4.5 of function process_courses
### processor.php: restore version 4.5 of function call_trigger
### Fix step email context course id
### call_trigger: mtrace only when called by cron
### Fix behat tests interaction.feature and manual_trigger.feature
### Step libs' function process_course error: make sure course is of type stdClass
### Fix unit test process_error_test
### Add additional jobs to run in ci-file
### Fixed error occurring when renaming field manual to manually during the upgrade


## Version 4.5.4 (v4.5-r5, 2025-06-23)

### No php notice if string plugindescription is missing
### Fix adminapprove sql error single approve
### catch/prevent missing workflow error
### Fix uploadworkflow wrong redirect
### Workflowoverview: show also delayed trigger courses but only when still in delay
### Shift showdetails icon to block trigger
### activestep.php: make approval tab an active link
### Exclude trigger customfieldsemester from git
### mtrace processes without workflow and delete processes of removed courses
### Remove customfield_semester dependency
### Improve display of next run time
### Trigger byrole: introduce invert function
### Prevent deleting course 1
### Add step movecategory
### Add trigger lastaccess
### Fix lastaccess error when no courses found
### Add filter form to procerror page
### Categories trigger: instance settings should not be editable
### Shift subplugins list to own page
### DB field 'manual' now reserved word in mysql version 8.4, change to 'manually'