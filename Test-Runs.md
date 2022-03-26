Test runs are what drives traverse in the direction you want to take. This is the file where you specify what reporter config to use, logger config, tests to execute, test configurations and capabilities (browsers).

## Test Run JSON Settings

* testRunName
  * You can call your test run anything you want. This is the name of this overall execution.
* loggerConfig
  * The name of the logger config you want to use. The file must exist or traverse will throw an error.
* reporterConfig
  * The name of the reporter config you have set up. The file must exist or traverse will throw an error.
* platform
  * Either ‘desktop’ or ‘mobile’. This is used to calculate certain locations in the framework, for example, the capabilities folder for the driver. 
* capabilities
  * list the different capabilities this test run will execute on. Capabilities are targeted at the driver, thus you will usually have ‘chrome’, ‘firefox’ or ‘iPhone8’, ‘galaxyS5’ etc. Capabilities must match the actual capability files stored in the driver directory.
* tests
  * This is a list of tests that must be executed. The data type is an array of arrays. The inner array is a max of 3 strings. The array is a map to your test/s. First, it's the test pack `(directory name)` then the Test Suite `(.py file)` then the Test Case `(name of the method inside the .py file)`. If all this is jargon let's scroll down a bit to an explanation.

## How tests are added for execution

* Test Pack – Test Suite – Test Case
  * **Test Pack** = The folder/directory in the tests folder/directory
  * **Test Suite** = The .py file that contains tests
  * **Test Case** = The name of the method inside the .py file (test suite) which must be executed.
* The array is then declared like:
  * `[“api_tests”, “user_endpoints”, “get_all_users_no_filters”]`
* To make things easy if you want to run an entire ‘Test Suite’ you can use an * to achieve this like:
  * `[“api_tests”, “user_endpoints”, “*”]`
* Of course, you can take it a step further and choose to run an entire ‘Test Pack’
  * `[“api_tests”, “*”]`
* Finally, if you are happy to run absolutely everything then:
  * `[“*”]`


## Creating a Test Run
There is already an example provided with the framework. All you need to do is copy-paste the example file, then rename it. Ensure you remove the .example extension so it becomes a .json file.

