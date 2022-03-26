The reporter config JSON file is responsible for telling the reporter module how you want test results reported. 

### Reporter settings

* **reportsFolder**
  * Enter the location you want reports saved to. If you leave this empty it will be the default. The default is the reports directory in traverses' root folder. 
* **reportMethods**
  * An array of how the report will be delivered. The reporter will use each method listed. Possible methods are currently: `email`, `html` and `cmd`
* **htmlTemplate**
  * This is the name of the html template you want to use stored in /traverse/core/html_report. Leave this blank and the default result table is used. Using "plain_report" allows you to manage your own custom looking report from within your tests. This is powerful if you want to use the framework for reporting.
* **emailSettings**
  * `senderEmail`
     * This will be the email used to login and send the email
  * `senderPassword`
     * Password for the email account above
  * `mailingList`
     * Enter the array of emails you want this email sent to.
  * `smtpServer`
     * Self-explanatory, Gmail is smtp.gmail.com
  * `smtpPort`
     * Self-explanatory, the most popular port is 465
  * `emailSubject`
     * This will be the subject of the email when it is sent to the addresses on the mailing list. If this is entered it takes preference over the test run name. If you leave this blank it will use the test run name as the email subject. 
* **onFailure**
  * `emailReport`
     * Should this test run result be emailed if it fails? If false it will send the email to the mailing list below instead. This is a use case for reports to ensure if a failure occurs it is not sent to stakeholders but rather sent to somebody else to investigate. 
  * `mailingList`
     * List/array of email addresses you want the failure to be sent to.
* **reportHistory**
  * `daysToKeep`
      * How many days should a report be kept for? This setting only applies to stored reports such as HTML files.

### Example of a reporter config
![image](https://user-images.githubusercontent.com/27970601/160234479-64bb6570-bfa8-40f7-89da-1ea70445deb1.png)

