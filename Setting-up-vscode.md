1. Install the python and pylint plugins [the Microsoft one] (you will likely be prompted for these automatically)
2. Create a .env file in the top level (where zone0 robot.py goes)

       PYTHONPATH=.\competition-simulator-sr2021.8\modules

3. Restart vscode and you should now be able to get code-insight hints from sr.robot classes

This will only work if you open the folder in vscode. If you only open robot.py then it won't work.