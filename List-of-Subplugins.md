**Be aware: The subplugin structure will be replaced by hooks within the next few months!**

### Build-in Triggers

* **Activity** - Selects all courses with at least one instance of the eligible activity or an activity-set.

* **By Roles** - Triggers if a specified role is misssing in a course for a certain timespan.

* **Categories** - Selects all courses of a course category.

* **Customfield Date Delay** - Triggers if the value of a specifiable date-type customfield is after a point in the future.

* **Customfield Semester** - Trigger courses by the course custom field of type 'semester'.

* **Delayed Courses** - Includes courses delayed for other workflows and optionally generally delayed courses.

* **End Date** - Defines the time that has to pass after the course end date has been reached before this workflow starts.

* **Last Access** - Triggers when a specifiable period after the last access to the course has passed.

* **Manual** - Entitles authorized non-admins to initiate this workflow.

* **Never Used Courses** - Triggers courses that have not been modified since they were created.

* **Opencast** - Selects all courses with at least one Opencast video integration.

* **Semester Independent** - Include or exclude courses that have no valid start date or no appointed custom field semester.

* **Site Course** - Includes the site course (ID = 1) in the workflow. Be careful!

* **Specific Date** - Defines time slots at which this workflow should run.

* **Start Date** - Triggers courses whose start date falls within a specific time window.

* **Start Date Delay** - Defines the time that has to pass after the course start date has been reached before this workflow starts.


***


### Build-in Steps

* **Admin Approve** - Demands an approval of any sysadmin before coninuing the workflow.

* **Create Backup** - Initiates a backup of the triggered courses.

* **Delete Course** - Initiates the deletion of the triggered courses.

* **Duplicate Course** - Duplicates each triggered course.

* **Email** - Informs course executives of the upcoming deletion of a triggered course.

* **Make Course Invisible** - Hides a course for participants.

* **Move Category** - Moves all triggered courses to a defined course category.

* **Create Adhoc Backup** - Enforces the backup of scheduled courses immediately by using adhoc tasks.

* **Set Course Customfield** - Sets a course custom field to a defined value.
