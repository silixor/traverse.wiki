# Execute Traverse – Check if it works
This assumes you used the example files without changing anything in them. What this means is they will execute the example tests for us. These are designed to work every time, if something fails then we have a setup issue. 

### First, we must add a set of tests that are expected to pass and fail.
1. Go to the root folder of traverse, we are going inside the “test_runs” folder.
2. Open up your default test run .json file
3. Add the following or ensure this test is added: ["functional", "error_tests", "*"]
4. Here is an example of what my test run json file looks like:

![image](https://user-images.githubusercontent.com/27970601/160209706-e372bf7c-d54d-4642-b000-dd27b63e2630.png)

### Next, we ensure the reporter config includes the “html” report method
5. Go to the reporter director /traverse/config/reporter
6. Open your default .json reporter file
7. Ensure the “html” method is added to the key “reportMethods” like this:

![image](https://user-images.githubusercontent.com/27970601/160209742-ebeb4b1a-fccb-4c02-82c5-19508d44ca0a.png)


### Now we can confidently execute traverse and see the result
8. Open your terminal or cmd
9. Navigate to the root directory/folder of traverse
10. Execute the command “`traverse.py -C default -T default`"

    a. Note MAC may differ similar to the commands used in the setup process.


We are expecting the run to execute and open an html report in our browser. The report returns something like this:
![image](https://user-images.githubusercontent.com/27970601/160209823-f491a58c-f43f-4c01-83e1-b9576e03a286.png)



