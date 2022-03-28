In this tutorial, we are going to create a new GUI test and use Selenium directly in our test through the Traverse framework. You can directory access the driver and bypass traverse's magic if you want or you can see how to manage your hooks and UI automation using Traverse's maximum potential. For this reason, I will begin the tutorial with the quick and dirty implementation and then upgrade it to a more sustainable version. This way you get to experience both worlds. 

## Create your test

Let's start by creating a new test called gui_tutorial/swaglabs (`traverse.py -N gui_tutorial/swaglabs`)

## Investigate the product - Look for hooks

Now we have a new test ready to start but we are not going to just jump in quite yet. Let us go to the website under test and look for some hooks. 
For this, I go to: https://www.saucedemo.com/ 

Using my browser's developer tools, I right-click and 'inspect' various elements on the website. For this particular site I can see the below hooks I can use:
username = "user-name" <- This is an ID
password = "password" <- This is an ID
loginBtn = "login-button" <- This is an ID

Once I login I can find some more hooks on the home page:
productsHeading = "//span[contains(text(), 'Products')]" <- This is an Xpath

This is so I can identify if the elements on the home page can be found, this will tell the automation it navigated to home successfully. 

## How I get my XPath's

I will just touch on how I got that XPath. First I noticed there was no ID easily available. This usually leads me to XPath's. Now I know there are a lot of opinions in the industry about using Xpath's and some I agree with however if a QA engineer takes the time to write 'robust' XPaths instead of the common copy-pasting, then you will have reliable hooks to work with. 

Take my XPath above, I am looking for a span element that contains the text "Products". I use developer tools to help me validate my XPaths to ensure they return only the element I want. How do I do this? It's simple! Activate your console on developer tools, then enter in $x(""). Now inside the two "" you enter the XPath you have created to see what elements it returns. If the results are satisfactory you can use it as a hook for automation, if not then keep analysing the page to see what you can use. 


## Building the test (Quick & Dirty)

**To be continued**


## Building the test (Much Better!)

## Setting up a hooks file
Let's move on. We now go to the driver directory in Traverse. This is /traverse/driver. 

We want to go inside the 'hooks' folder. There you will find an example hook file. Let's copy-paste it in this directory to create a duplicate. Rename it "swaglabs". 

Inside we have 3 example hooks, but we are going to replace these hooks with our newly found hooks on the swaglabs website. Below is the file after I am done adding my hooks:
  
![image](https://user-images.githubusercontent.com/27970601/160498110-889a1c10-98d8-4ff9-af98-459e5e5c2793.png)




**To be continued**






**PS: Still under construction**