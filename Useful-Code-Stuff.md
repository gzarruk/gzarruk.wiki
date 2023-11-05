Collection of code snippets or useful things that are not frequently done (and easily forgotten) but important to move you along in coding. help 

### Updating your python version in VS Code, with pyenv and poetry
I do this every time when upgrading my projects to a new python version. And I used to always forget the steps. There's probably another way to do it clicking around in VS Code, but this is the method that has worked for me.

This process assumes that you already have poetry as your dependency manager, pyenv installed and a `.venv` folder in your project root directory. 

> TIP: To create virtual environments in your project directory using poetry, use:

    poetry config virtualenvs.in-project true

Before starting, open a terminal and navigate to the root folder of your project, where the `.venv` folder is.

##### Update pyenv and install new version of python


    pyenv update 
    pyenv install 3.11.2 # Install the version of python you want to use

##### Remove the existing `.venv` and rebuild it with the new python version

    rm -rf .venv
    poetry env use $(pyenv which python)
    poetry install
