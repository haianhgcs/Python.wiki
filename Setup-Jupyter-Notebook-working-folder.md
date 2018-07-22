Assumption that you already install Jupyter Notebook successfully. This setting is apply for Windows OS
1. Generate configuration file
Open Jupyter terminar and type this:
```
jupyter notebook --generate-config
```
2. Update configuration file
2.1. Search for **C:\Users\your_username\.jupyter** folder, and right click to edit the jupyter_notebook_config.py
2.2. Search for **#c.NotebookApp.notebook_dir =''** then modify it
```
c.NotebookApp.notebook_dir = 'C:\\Users\\username\\Python Projects'
```
- Make sure to remove #, as it is as comment.
- Make sure to double slash \\ on each name of your path. 
- Make sure there is no slash at the end of the path
- Make sure press Ctrl+S to save the config.py file !!!

3. Go back to your cmd and run 
```
jupyter notebook
```