**Be aware: The subplugin structure will be replaced by hooks within the next few months!**

### Build-in Triggers

* **Activity** - Selects all courses with at least one instance of the eligible activity or activity set.

* **Trigger courses by roles missing** - Triggers if a specified role is misssing in a course for a certain timespan.

* **Categories** - Selects all courses of a course category.

* **Customfield date delay** - Triggers if the value of a specifiable datetype customfield is after a point in the future.

* **Customfield semester** - Trigger courses by the course custom field 'semester'.

* **Include delayed courses** - Includes courses delayed for another workflow and optionally generally delayed courses.

* **End date** - Defines the time that has to pass after the course end date has been reached before this workflow starts.

* **Last access** - Triggers when a specifiable period after the last access to the course has passed.

* **Manual** - Entitles authorized non-admins to initiate this workflow.

* **Never used** - Triggers courses that have not been modified since they were created.

* **Opencast** - Selects all courses with at least one Opencast video integration.

* **Semester independent** - Include or exclude courses that have no valid start date or no appointed custom field semester.

* **Suite course** - Includes the site course (ID = 1) in the workflow. Be careful!

* **Specific date** - Defines time slots at which this workflow should run.

* **Start date** - riggers courses whose start date falls within a specific time window.

* **Start date delay** - Defines the time that has to pass after the course start date has been reached before this workflow starts.


***


### Build-in Steps

* **Admin approve** - Demands an approval of any sysadmin before coninuing the workflow.

* **Create Backup** - Enforces the backup of scheduled courses immediately by using adhoc tasks.

* **Create backup** - Initiates a backup of the triggered courses.

* **Delete course** - Initiates the deletion of the triggered courses.

* **Duplicate course** - Duplicates each triggered course.

* **Email** - Informs course executives of the upcoming deletion of a triggered course.

* **Make Course Invisible** - Hides a course for participants.

* **Move Category** - Moves all triggered courses to a defined course category.

* **Create Adhoc Backup** - Enforces the backup of scheduled courses immediately by using adhoc tasks.

* **Set course custom field** - Sets a course custom field.
