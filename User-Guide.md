# User Guide
## Payroll Submission
* Users directed to the payroll landing page simply have to click on the "Submit Payroll Information" button to be taken to the form. There the user must submit their desired payroll information and click submit on the form. The backend will calculate the necessary fields, post the information to the database, and generate an excel document with the submitted totals.
## Known Bugs
* When the excel document is generated the file must be downloaded to the user's client and deleted from the server or an exception will be thrown on the next user's submission. Possible Mitigations are giving each submission a unique id (like the user's MSU ID) until it is deleted from the server or directly downloading the file to the user's client with no intermediary action.


-M