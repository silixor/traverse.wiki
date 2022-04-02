In this tutorial, we are going to create a new GUI test and use Selenium directly in our test through the Traverse framework. You can directory access the driver and bypass traverse's magic if you want or you can see how to manage your hooks and UI automation using Traverse's maximum potential. For this reason, I will begin the tutorial with the quick and dirty implementation and then upgrade it to a more sustainable version. This way you get to experience both worlds. 

## Create your test

Let's start by creating a new test called gui_tutorial/swaglabs (`traverse.py -N gui_tutorial/swaglabs`)

## Investigate the product - Look for hooks

Now we have a new test ready to start but we are not going to just jump in quite yet. Let us go to the website under test and look for some hooks. 
For this, I go to: https://www.saucedemo.com/ 

Using my browser's developer tools, I right-click and 'inspect' various elements on the website. For this particular site I can see the below hooks I can use:
* username = "`user-name`" <- This is an ID
* password = "`password`" <- This is an ID
* loginBtn = "`login-button`" <- This is an ID

Once I login I can find some more hooks on the home page:
productsHeading = "`//span[contains(text(), 'Products')]`" <- This is an Xpath

This is so I can identify if the elements on the home page can be found, this will tell the automation it navigated to home successfully. 

## How I get my XPath's

I will just touch on how I got that XPath. First I noticed there was no ID easily available. This usually leads me to XPath's. Now I know there are a lot of opinions in the industry about using Xpath's and some I agree with however if a QA engineer takes the time to write 'robust' XPaths instead of the common copy-pasting, then you will have reliable hooks to work with. 

Take my XPath above, I am looking for a span element that contains the text "Products". I use developer tools to help me validate my XPaths to ensure they return only the element I want. How do I do this? It's simple! Activate your console on developer tools, then enter in $x(""). Now inside the two "" you enter the XPath you have created to see what elements it returns. If the results are satisfactory you can use it as a hook for automation, if not then keep analysing the page to see what you can use. 


## Building the test (Quick & Dirty)

Lets go to our newly created test suite "`swaglabs.py`". In here I am going to uncomment the `self.driver = DriverActions(`... line so we get access to selenium. Now I remove the 2 single quotes so the line reads: `self.driver = DriverActions(self.test_def)`. See below for what it will look like:
  
![image](https://user-images.githubusercontent.com/27970601/161381025-6f6f23d7-13e6-4818-ba03-20f5467fefca.png)


We can now proceed to add a test case. I am going to call it "login_successfully". 
  
![image](https://user-images.githubusercontent.com/27970601/161381059-970b92c1-443d-4d71-b23b-97f9c36807b0.png)


I will not go into each detail on selenium and the driver, instead, I am going to write out the test, show it and then explain the steps I took. See below for the swaglabs login test:
  
![image](https://user-images.githubusercontent.com/27970601/161381471-d1971859-b6c1-4597-a149-aaa88d93133d.png)


So what has happened? First and easiest, I added a docstring (description) for the test. You can see this on line 18. On line 20 we launch the URL for swaglabs. Line 21 is going to wait for the login button to be visible. Line 24 and 25 are filling in the username and password fields. Line 26 will click the login button. 

Finally, line 29 is going to wait for the products heading so we know the homepage loaded (a way of an assertion) and then take a screenshot for proof our test is completed. 

### Test our test!
Let's execute this to see if it runs as expected. If you already followed the setup steps for Traverse then all you need to do is open your test run .json file and add our new test into it (see below for mine). Then execute in debugging mode (VS Code) and watch the automation do its tricks. 
  
![image](https://user-images.githubusercontent.com/27970601/161383736-98e8e4e5-c01e-4750-a8ee-c822446c6df2.png)

**Final note:** To finalize I want to mention that in the test run ensure you have the right browser added to the capabilities list. For me it is chrome but maybe you prefer another. Remember that if you need a capability for another browser, all you need to do is create a new capability under the driver folder: "`/traverse/driver/capabilities/desktop`". These capability files follow the same structure as selenium ones. 


### Where to now?
This is really simple and in terms of maintenance if we just have a few tests it would be fine however in real world scenarios for automation of products we always experience hooks that change, URLs that are updated and features that are "improved". This means we must make it easy to update our hooks in case of future updates. Continue reading and we will take this test and improve it to be scalable.


## Building the test (Much Better!)

### Setting up a hooks file
Picking up from building a test quick & dirty, we had captured a few hooks to work with.
* username = "`user-name`" <- This is an ID
* password = "`password`" <- This is an ID
* loginBtn = "`login-button`" <- This is an ID
* productsHeading = "`//span[contains(text(), 'Products')]`" <- This is an Xpath
  
With this information on hand, we go to the driver directory in Traverse. This is /traverse/driver. 

We want to go inside the 'hooks' folder. There you will find an example hook file. Let's copy-paste it into this directory to create a duplicate. Rename it "swaglabs". 

Inside we have 3 example hooks, but we are going to replace these hooks with our newly found hooks on the swaglabs website. Below is the file after I am done adding my hooks:
  
![image](https://user-images.githubusercontent.com/27970601/161384418-b3fe9b11-2a89-4ff5-8c15-ac169c2be2e9.png)


To make our test use the hooks file instead of the hardcoded values we used, first we must add on line 13 an additional parameter to DriverActions, this is going to be the name of your hook file. 

Then we need to change each driver call on lines 21, 24, 25, 26 and 29. We are going to remove the locate by and the actual ID and XPaths and replace it with 1 parameter which will be the "key" in the hook file. For example if we want to click on login, we will not write: `self.driver.select_element('login-button', LocateBy.ID)` but instead we will write it as: `self.driver.select_element('signIn_btn')`. Notice the relation now, we are only giving the name of the key inside the hook file and we name this whatever we want. This gives us the power to make our own naming conventions and allow the tests to reference that instead of a hardcoded value so when a developer makes a change all we need to do is update the hook file and the tests require no updates. 
  
![image](https://user-images.githubusercontent.com/27970601/161384347-3dc18ccf-197a-4812-9f1f-71ed313e607b.png)

You may notice the LocateBy has been removed from the imports as well. Additionally, the fill-in field methods for the driver has 2 parameters. The methods in the framework do have helper text so just check what arguments a method may need.

As a  final check, we add this to our test run if you have not done so already, then execute and see the results:
  
![image](https://user-images.githubusercontent.com/27970601/161384325-b7189cd5-2e79-474c-99f1-ff6258535204.png)



