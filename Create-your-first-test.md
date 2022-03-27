We will start from the very beginning and explain step by step how to add your own test and execute it. Other tutorials may not repeat some of the basics learnt in this one. 

## Creating a new test
First, we must actually create a new test. Traverse has a command we can use to get the template built for us. 

1. Open your terminal/CMD (depending on your setup you might need to run it as admin/root)
1. Change your directory to Traverse's directory. On windows, I use the "cd" command
1. Now enter the command "traverse.py -N tutorial/my_test" and press enter
  * Note on MAC it may differ slightly on how to call python similar to the first setup steps.
1. This will generate a new test under the "tests" directory. If you proceed to go inside the tests folder you will find a new folder called "tutorial" and inside that a new .py file called "my_test".
1. Now we move on to the next phase

## Adding a test case
With the newly created test, we must now add a test case to it. A test case is basically a python method inside the python file. 

In VS Code or your preferred editor, open the new test we created (/traverse/tests/tutorial/my_test). The file looks a bit empty with some basic code in it. As of this writing, this is what mine looks like:
  
![image](https://user-images.githubusercontent.com/27970601/160272578-e82f06bb-cf6a-4d43-a7ba-9bcf5a016fe3.png)

Next, we add a test case. Let's call this test case "my_first_test". After adding it this is what it looks like:
![image](https://user-images.githubusercontent.com/27970601/160272615-9f823a39-51b9-4f19-9bcf-25890c074a94.png)

Notice I follow "snake_case" standards for python when naming my methods. You can of course use pascal or camel case, it does not follow best practices but at the end of the day, programming is very opinionated. 


Now we must add some code in. I am keeping this very very basic so we will not be calling an API or launching a GUI. Let's add a few lines of code like below to our test:
![image](https://user-images.githubusercontent.com/27970601/160272805-375517a1-edc7-4cd2-8a42-3da56a275e99.png)

A few things to take note of. First I added some text into the docstring. The docstring is the orange text under the method name (test case title). This is a helper text used to explain what this method or test case is trying to accomplish. I suggest always filling them out and making sure they are accurate, especially if you plan to have automation automatically create test cases on a system like TestRail. 

The next thing you will see is the test itself. I split my automation tests into Setup / Execute / Validate. In traditional QA this would be Preconditions / Steps / Expected Results. 

Our test is very basic, we start off with some apples and oranges. During execution, some apples and oranges are added or removed respectively. Lastly, we assert to ensure the values of these apples and oranges are what we expect. 


## Execute our new test
Now we are ready to run our test. If you follow all the initial setup steps you should have a default.json file under your test runs directory, like below:
 
![image](https://user-images.githubusercontent.com/27970601/160272994-b0e6c17e-1476-4033-ae46-4db62fdbdae6.png)

Let's open that file and add our new test to it. To add more context we are planning to execute this via VS Codes debugging interface. If you do not use VS Code other code editors will have their own debugging methods, if you are running this without a code editor then it can be executed via the terminal/CMD.
  

![image](https://user-images.githubusercontent.com/27970601/160273151-1a2c376e-0389-4de1-b1c7-47f4ecc273c3.png)


Now all that is left is to execute your test. I do this via VS Codes debugging interface (see below). If you followed the setup steps you will have a similar setup and should see the correlation. 
 
![image](https://user-images.githubusercontent.com/27970601/160273206-63161ac3-acba-4f5b-9c06-ce6af1d5f954.png)

