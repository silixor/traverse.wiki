API tests are really easy to add to Traverse. We are going to jump right in with an easy example of a public API. 


## Create the test
As in the basic tutorial of creating your first test, we must create another one using the command in traverse like: "`traverse.py -N agify/api`"

Information on the agify API can be found at: https://agify.io/ 
  
We are going to add 2 tests to validate the agify API. Add the tests like below:
  
![image](https://user-images.githubusercontent.com/27970601/160273514-742e63dd-473d-408a-844c-9f3b3696d4dd.png)

## Adding the API test logic
The 'requests' package allows us to make API calls and handle responses. We will be using this package in our API test along with the JSON package so we can convert the API response into something easy to work with. To start let's import the requests and JSON packages like below:
  
![image](https://user-images.githubusercontent.com/27970601/160275805-ed770b5c-a5ae-4000-9d9a-7b43bbd4b45c.png)


Now in the test, I will write out the below:
  
![image](https://user-images.githubusercontent.com/27970601/160275909-d18c3f6f-fea4-4533-a630-2b50fbe43cd6.png)

First I set up a name and the URL we are going to send a request to. To execute I am simply using the requests package to make a get request with the URL and storing the response I get into 'response'. Next, I load the response_body using the JSON package into a Python Dictionary. This makes it easier to work with and assert. 

Finally, below we assert that the status code is a success 200. We also ensure it returns the correct name and that our age and count values are greater than 0. 

To be complete, let's fill out the second test as well:
  
![image](https://user-images.githubusercontent.com/27970601/160276127-5df712b1-00d0-4f57-b4cc-e6fe04072ff9.png)

I now proceed to add these 2 tests to my test run and execute them. They pass!
  
![image](https://user-images.githubusercontent.com/27970601/160276361-a6c6cefc-82df-474a-bc45-8165c3a3e920.png)

## Going a step further - Use a configuration
So far we have written our test values in the actual test however we can go a step further by making these a configuration. Imagine we wanted to execute these API tests for not just 1 name but 5 names? Would you script 5 more tests? That is too much work. 

Instead, we can add configurations using the .json file that was created with our test. If you open this file by default it looks like this:
   
![image](https://user-images.githubusercontent.com/27970601/160276442-fb83c2f8-7168-480b-9e58-e0fd74d9df43.png)

Test configurations can be listed under the key "`testConfigurations`". Each item/key you add will be the name of the configuration and a list/array of values. In our case we want to test 5 names, so we add them in like this:
  
![image](https://user-images.githubusercontent.com/27970601/160276496-00d0d203-f647-457e-b7e8-26af5752c3e7.png)

Notice I changed config1 to name and then listed the names we want to be tested. In terms of "`excludedEnvironments`" this is an extra safety measure in case this particular test must not execute on certain environments. We can ignore this for now. 

Let's change our test to use the config value instead of our hardcoded value:
  
![image](https://user-images.githubusercontent.com/27970601/160276593-c62ceee8-01b9-4d00-9611-4703250fd1ce.png)

As you can see, our name variable is now removed and we added the code self.test_def.test_config_value. What this does is say "_Whatever the config value is please use that in my URL_". This way we can now set up configurations instead of hardcoded values.

When you execute this again you will now get 10 executed tests. This is because the framework automatically took the configurations and executed each config per test in the test run. Since we declared 5 names and had 2 tests, 5 X 2 = 10. This can be scaled to hundreds of tests as you build large test packs for your product. 
  
![image](https://user-images.githubusercontent.com/27970601/160276866-cf150ec5-912d-4b10-b222-f8698cb3c79e.png)

  
These tests are part of the default tests shipped in the source code. You can refer to them under the tests directory. This tutorial is called "tutorial_agify"
