# Setup VS Code / Running Traverse - Debugging
VS Code is a very popular code editor and provides us with powerful debugging capabilities in Python. For this reason, I will share my setup to make it easier for others to jump on board faster. 

For VS Code extensions I am using Pylance and Python. They are quite standard. 

Now proceed to your debugging tab on VS Code. If you do not have a launch.json file then it will prompt you to create one. If you do have one you can click on the little gear icon to open it. Either or, please click the gear icon or create a JSON file now. 

Below is a snippet of the code in my launch.json file. The most important keys to reference are “program” and “args”. For “program” this is the location of traverse and must reference traverse.py. Ensure this is correct or it will fail.

![image](https://user-images.githubusercontent.com/27970601/160210137-e3296075-da29-4f0f-bd2b-9a91d3766fa3.png)


Next, the args we pass in are similar to what we did in an earlier segment when we called the traverse file from our terminal in the section “Execute Traverse – Check if it works”. --config will be followed by our executor config name and --testrun will be followed by our test run file name. Notice no file extensions are added, just the name. 


That's it! If you save that file and run debugging, it will fire up traverse in debugging mode. 