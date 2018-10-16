## Creating a new archive
### Archive Structure
The Archives are organized as follows:
Each project should have its own _archive_. 
Each of those archives has a separate folder in the same directory as the main program. 
The folder name is the _archive name_.
The archiving program expects a file named 'project.ini' in the archive directory, where all the project specific settings and paths are stored.

Let's say you have a project called 'some-project' that you want to archive. 
First, create a new folder 'some-project' in the program directory and in this folder create a 'project.ini' file. 
The directory should look like this:

    ace.py               # The main executable
    experimentarchiver/  # The experimentarchiver module
    some-project/        # Archive for your project 
        project.ini      # Project specific settings go in here

### Setting up the archive 
Every project has a different structure. 
Because you probably do not want to change the whole structure of your projects just to be able to use this archiving program, the aim is to make it as generic as possible.
Nevertheless, some basic assumptions on the project structure have been made.
But first, let's see how to set up the archive for a very simple example project.

This hypothetical example project is located in

    /home/path/to/project/




## Project Setup
