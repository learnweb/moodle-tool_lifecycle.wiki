# Version 5.2.1 (v5.2-r2, 2026-08-17)

## Website Administration: Move Lifecycle from Tools to Courses(!)

Now you find the lifecycle tool under "Courses"!

<img src="http://v2202406227872275308.bestsrv.de/images/UnderCourses.png" width="70%" height="70%" alt="New units for worfklow delays" style="border:1px solid black;">

## Opencast step: Moodle-Opencast 5.x-ready and new setting "confirmation mode"

The Opencast step is now compatible - and only works with - Moodle-Opencast version 5.x.
Now, as a sysadmin, you can specify for each Step instance whether every course processed by that Step—for example, a course from which Opencast videos are to be removed—must first be approved by a teacher or not. 

<img src="http://v2202406227872275308.bestsrv.de/images/confirmationmode.png" width="70%" height="70%" alt="New trigger neverused" style="border:1px solid black;">

## Introduce course deletion log list

Under **"Active Workflows"** you find the link to the new table of course deletions. Here you can see how many courses, course modules and course participants have been deleted so far. The deletions have been recorded since Lifecycle version 5.1.5..

<img src="http://v2202406227872275308.bestsrv.de/images/coursedeletions1.png" width="70%" height="70%" alt="New units for worfklow delays" style="border:1px solid black;">


***


<img src="http://v2202406227872275308.bestsrv.de/images/coursedeletions2.png" width="70%" height="70%" alt="New units for worfklow delays" style="border:1px solid black;">

## Errors page: add search for course id

On the workflow errors page you can now search for the course-id as well.

## run.php only for current workflow

"run" (run.php) called by workflowoverview now only executes processes of the current workflow

## Step createbackup: Make backup mode an instance setting

Now you are able to set the backup mode of every step instance to "general" or "automated".

## Fix buggy course search feature

The course search feature on the Active Workflows page should now work correctly. Entering a number searches for the corresponding course ID.

