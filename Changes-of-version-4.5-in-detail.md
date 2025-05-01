# Lifecycle Version 4.5

There are many changes to the plugin in version 4.5, most of them at the surface. If you have questions I hope you will find the answer here. If not just send me an email to: [thomas.niedermaier@uni-muenster.de](mailto:thomas.niedermaier@uni-muenster.de).

While working at these changes some more ideas to improve the tool came to my mind and I have already a wishlist for the next release in mind. If you have some new ideas too please create an issue here or contact me via email.

We have also a thread at the "Moodle an Hochschulen"-Forum: [TBD](https://moodle.hu-berlin.de/course/view.php?id=37191)

## Add validation for step form (#226)
## Allow steps to run when course no longer exists (#222) (#223)
## Add checkbox "only once a day" to admin setting for trigger specificdate (#221)
## In case the action column is empty display a string (#217)
## Store log data of sending emails in database (#218)
## Email: add ##shortcourses## placeholder (#215)
## Show category of specified level in interaction tables (#216)
## Use field courseid for logging events (#203)
## Fix error when otherindex does not exist (#192)
## Email: Clear separation in courses-list (#231)
## Administration subpages organized by tabs (#237)
## Workflowoverview draft workflow: Introduce "Activate"-button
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