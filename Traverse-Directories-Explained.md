### root(traverse)
* 	Top-level, where the main traverse.py file lives. We are talking about this directory now. All execution begins with traverse.py

### traverse/core
* 	This is the home of the core framework files. It holds the key logic to running and controlling the framework, from profiling to execution to reporting and logging.
* 	No need to ever worry about this directory unless you plan on modifying the framework itself. 

### traverse/driver
* 	This is mainly for selenium at the moment, however, it is possible to integrate with another driver, but this would require some planning.
* 	Inside you will find the driver_config_json file, which handles all configurations specific to the driver, p.s. if we had to integrate another driver, we could add a config here to select the different driver instead of selenium. 
* 	Capabilities are where you would store your JSON objects for devices that selenium or Appium uses. Remember to add them to the correct platform folder
* 	"Hooks" is a directory where you can store any hooks for the product under test. The hook files are explained later in this documentation.

### traverse/product
* 	This is where you would create a directory specifically for your product. Great for specific logic that is for your application, for example, if you have a method to retrieve all "active" users from database ABC, then you have the freedom to create a module for your product and add all custom methods there. Note there is a README.txt file in this directory.

### traverse/utilities
* 	Any modules, logic or code used to assist the framework, product integration or tests is stored here and imported where necessary

### traverse/tests
* 	This is where all tests are stored for the product you are testing. Note this folder’s location can be changed via the executor config. This is especially helpful if you want to further organise your tests into different categories for multiple integrations or products. 

### traverse/reports
* 	This is where all reports will be saved if you choose the ‘html’ reporting method in the reporter config. You can change the location in the reporter config if you wish. 

### traverse/logs
* 	The logs folder stores any logging information based on the logger config settings you specify. Log files are just text files with information on errors/alerts or debug data.
