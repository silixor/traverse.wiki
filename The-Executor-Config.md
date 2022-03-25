This is the config that controls the execution of the framework. It is useful to have different settings for different environments, for example, parallel tests might be fine on a staging environment due to the better hardware but for the test environment, it might cause trouble if too many API requests occur for information on the database in short intervals.

- **testsFolder**: Leave this blank and it uses the default location in the traverse root folder /traverse/tests. If you find the current structure of Test Pack – Test Suite – Test Case is not deep enough for you to efficiently manage your tests and their structure, then you can always create a new tests folder and add its location in this settings, this way when the framework executes it will look at the folder you specify. 
- **parallelTests**: How many tests must execute at the same time? If this is 0 it will be one test at a time, if you set it to 1 then 2 tests at the same time etc. 
- **testRetries**: If tests fail how many times should the framework retry them?
- **debugEnabled**: This just enables certain debugging logs in the framework. It can be used in your integrations or tests if you plan to log debug information.
- **testResultUpdates**: If this is true then as tests execute they will return the test result to the console/terminal. 
- **liveEnvironmentName**: Very important. The framework has a fail-safe where if you accidentally execute a test run for staging but forgot to change the environment, this can prevent it from executing in production. However, you must enter the live environment name for it to work. The name is what you call it, it can be anything you want. 
- **environmentName**: Name of the environment you want this execution to take place on. 

Note: Environment names have minimal impact on the logic of the framework. They are created to divide the tests and report accurately which environment this execution was targeted at. The names can also be used when you integrate a product into the framework if you have different settings for each environment. What if you have different DB settings for Test/Staging, with environment names you can use that as a key to loading the configurations for the right environment.

### Example of an executor config:
![image](https://user-images.githubusercontent.com/27970601/160210400-318d8b1c-3f5b-4b27-9099-efea432de4d5.png)

