This config controls settings for the logging module of the framework.

- **logsFolder**: If left empty will use the default folder /traverse/logs. If you add your own folder location it will store log files there instead.
- **logLevels**: This is an array of the log levels that will be logged. If you only add the “error” level then the framework logs only errors. Available log levels are: `error`, `alert`, `warning`, `debug`
- **logMethods**: This is how the logs will be logged. Available methods are: `email`, `slack`, `file`, `console`
- **customLoggerConfig**: This is the name of another logger config you want to be used IF custom logging is being utilized in your tests/integrations. Leave this blank and it uses the current config for custom logs. This is great if you want certain messages or emails to trigger under specific conditions to certain team members. 
- **emailSettings**:
  * senderEmail: This will be the email used to login and send the email
  * senderPassword: Password for the email account above
  * mailingList: Enter the array of emails you want this email sent to.
  * smtpServer: Self-explanatory, Gmail is smtp.gmail.com
  * smtpPort: Self-explanatory, the most popular port is 465
- **logHistory**:
  * daysToKeep: How many days should the logs be kept for? Any logs older than the specified days are deleted based on the directory in the setting “logsFolder”
- **slack**:
  * bearerToken: The bearer token given to you on the slack platform. You get this by creating an app using your slack account.
  * channels: What channels would you like log messages to be sent to? List them in this array. 
  * userMentions: A list/array of users you want to be mentioned when posting this message to get their attention.



Note: For email settings to work you may need to allow “unsecure” apps to use the email account you choose, this is especially true for Gmail. It is always suggested to use an email with a company name reserved just for automation.


### Example of a logger config:

![image](https://user-images.githubusercontent.com/27970601/160211577-71edfc96-27f4-4703-9907-fe2cb1ea2d3c.png)
