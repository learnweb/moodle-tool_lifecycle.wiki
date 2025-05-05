# Lifecycle Version 4.5

There are many changes to the plugin in version 4.5, most of them at the surface. If you have questions I hope you will find the answer here. If not just send me an email to: [thomas.niedermaier@uni-muenster.de](mailto:thomas.niedermaier@uni-muenster.de).

While working at these changes some more ideas to improve the tool came to my mind and I have already a wishlist for the next release in mind. If you have some new ideas too please create an issue here or contact me via email.

We have also a thread at the "Moodle an Hochschulen"-Forum: [TBD](https://moodle.hu-berlin.de/course/view.php?id=37191)

## Administration subpages organized by tabs (#237)

To be able to jump from one lifecycle page to another instantly tabs have been introduced. Every main function page is now callable with a tab link from any other page.

<img src="http://v2202406227872275308.bestsrv.de/images/lc_tabs.png" width="70%" height="70%" alt="Tabs to navigate">

## Workflowoverview draft workflow: Introduce "Activate"-button

If you are in the workflowoverview page of a workflow draft and you have fullfilled the criterias for activating the workflow you can do it here at the spot now. Just click the new "Activate" button. Notice: You have to add a trigger AND at least one step to get the activate button.

<img src="http://v2202406227872275308.bestsrv.de/images/lc_draft_activate_button" width="70%" height="70%" alt="Activate button in draft view">

## Allow steps to run when course no longer exists (#222) (#223)

Even if a course which is due to be processed by a step has been deleted in the meantime the step is able to continue to work on the other courses instead of throwing an error.

## Add checkbox "only once a day" to admin setting for trigger specificdate (#221)

Now there is an option to run a course selection run only once a day triggered by the specific date trigger and not the whole day (at every cron job cycle).

## In case the action column is empty display a string (#217)

Empty columns in course listings are filled with information strings. Also in the workflowdetails view there should be at least a "-".

## Store log data of sending emails in database (#218)

By activating an admin setting you can force to store data from the user notification emails sent by the email step to the database. User ID, course ID and timestamp are stored.

## Email: add ##shortcourses## placeholder (#215)

To be able to use short course names in the notification emails a new placeholder has been introduced.

## Show category of specified level in interaction tables (#216)

By means of two new admin settings it is possible to define the course category level that is shown in the interaction table.

## Use field courseid for logging events (#203)

Now the course IDs are written in the lifecycle events whenever it makes sense.

## Fix error when otherindex does not exist (#192)

This bug is now fixed thanks to Melanie Treitlinger.

## Email: Clear separation in courses-list (#231)

In the notification emails courses in course listings are now separated by line breaks.


## Workflowoverview: display delayed courses; courses lists also for triggers; search function in course lists
## Delayed courses page: confirmation needed when deleting all delays
## Workflowoverview: Display number and list of courses which are part of a process already
## Workflowoverview: search field for course lists only in case of paging
## The step adminapprove is now a fixed part of the lifecycle plugin
## Add triggers byrole and semindependent and step makeinvisible
## Replace triggers sitecourse and delayedcourses by workflow instance options
## Shorter tab texts and introduce tab titles
## Improve performance of get_count_of_courses_to_trigger_for_workflow
## Improve performance of processor
## Workflowoverview: separate course selection and course selection run triggers
## Prepare for not included trigger customfieldsemester
## Exclude processed courses from trigger counting
## After workflow creation you have to add course selection trigger at first
## At least one trigger and one step necessary for activating a workflow
## Add customfielddelay trigger
## Workflowoverview: Added possibility to select single courses for process