In this document I will explain how to run the program. To do this, you must have Python 3.6 and the virtualenv library. In this repository, the virtual environment needed to use this app is included in the file 'venv'.

After cloning the repository:

WINDOWS:

1. Open command line or terminal and move to a directory where you will install the virtual environment. Preferably, it should not be the same directory as the project (the one you just cloned) because it will bring conflicts if changes are made.
2. Create a virtual environment by using the command 'python -m venv env'.

**3. This step will differ depending on your Operating System.**
3a. For Windows, activate the virtual environment by running the command '\env\Scripts\activate.bat'. In the command line, you must be in the directory where you created the virtual environment.
3b. For Linux/MacOS, activate the virtual environment by running the command '. env/bin/activate'. In the terminal, you must be in the directory where you created the virtual environment.

4. Move to the directory of the cloned repository.
5. Install the requirements of the project with the command 'pip install -r requirements.txt'.
6. Run the program with the command 'python run.py'. 

Linux/MacOS
1. Open the terminal and move to a directory where you will install the virtual environment. Preferably, it should not be the same directory as the project (the one you just cloned) because it will bring conflicts if changes are made.
2. Create 