1. Because this is a Python framework, naturally we need Python. Go to https://www.python.org/downloads/ and choose the right Python version. As of this writing, the framework is tested on version 3.9.x. So any version of 3.9 will work.

2. When you run the Python installer, ensure to select “Add to PATH”. This is normally on the first page of the installation and adds the path to your operating systems environment variables for you.

3. Next download traverse from Github: https://github.com/direwolf279/traverse 
   * You can download it as a zip file or choose to checkout the repo.

4. Once you have traverse on your computer, open up a terminal or cmd and navigate to the root folder of traverse. 

5. Once in the root folder, execute this command: pip install -r requirements.txt
   * If you are on MAC, try running this: pip3 install -r requirements.txt

6. If you encounter errors on MAC, I received feedback that installing postgresql using homebrew (brew install postgresql) then running “pip install -r requirements.txt” worked. 

7. Well done! Traverse is set up and ready to rock!
