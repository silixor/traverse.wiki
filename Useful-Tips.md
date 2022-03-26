## Enable Py linting in VS Code

1. SELECT File >> Preferences >> Settings
1. Select Workspace settings
1. Open the settings.json file (Usually a small icon somewhere on the top right of the screen)
1. Add the following entries to the file:
        `"python.linting.pylintEnabled": true,
         "python.linting.pylintArgs": [
            "--enable=W0614",
            "--max-line-length=150"
        ]`
1. Save

## Change to view output in the debug console
1. Select Debug
1. Select edit configuration
1. Change 'integratedTerminal' to 'internalConsole'
1. Save, you now get the benefit of colour-coded feedback from traverse

## Pylint not working
1. Ensure your PATH variables are set up correctly in environment variables
1. Upgrade pip by using python -m pip install –upgrade pip
1. Also install pylint via pip, sometimes this has been missing for some reason: pip install pylint

## Pylint cannot resolve importing your modules
This is because to make Python 'see' a particular folder as a "module" you need to add an __init__.py file into the directory. This file can be empty. You can reference the core/driver and product folders as examples. They all contain an __init__.py file. 