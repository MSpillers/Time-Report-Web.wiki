## Deployment
**Requirements**
* Html 5
* CSS 3 
* PHP 8.1 
* PostgreSQL 12
* PHPSpreadsheet 1.25.2 
* Composer 2.4.4
The ideal runtime environment for this project is a Windows Server 2022 instance with XAMPP installed. Connection strings to a PostgreSQL-enabled database must be added at every $conn_string=""; location.
## Administration Capability
### Querying Payroll Information
* To query payroll information, an authorized admin must navigate to the payroll management page. There are two fields currently implemented. Submission of a single parameter either queries submitted pay information for a single user or all submitted records in a certain pay period. Submission of both parameters returns submitted payment information for a certain user within a certain period.
### Setting the Active Pay Period
* To set the active pay period, an authorized admin must navigate to the pay period management page. There are three fields currently implemented. Submission of the "Set active" field will first set all active pay periods to false and set the desired pay period active status to true. This will automatically update the payroll information form with the dates in that range. Submission of either of the other fields (but not both) queries the desired pay period and returns the record for that pay period to verify the active status.

-M