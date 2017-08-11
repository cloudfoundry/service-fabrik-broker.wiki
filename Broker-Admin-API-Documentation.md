This Document is used to list all admin APIs of Service Fabrik(SF) broker
# Out of Band (OOB) deployment backup APIs
## Schedule APIs
### Create Schedule
<h3> PUT /admin/deployments/:name/schedule_backup </h3>
<h4> URI Parameters </h4>
 - **name **: string (required) : the deployment name
           
<h4> Body Parameters </h4>
<ul>
<li> **type **: string (required) <br>
 the backup type (either online or offline) 
</li>

<li> **repeatInterval **: string (required) <br>
repeat interval of the backup. Supported formats: valid cron expression or human-readable intervals (ex. 4 hours, 6 hours 30 minutes,etc.) </li>

<li> **timeZone **: string (optional) <br>
timezone to consider when running the batch job. If timezone is not specified, then default timezone of UTC would be considered
</li>

<li> **bosh_director **: string (optional) <br>
bosh director name

</li>
</ul>