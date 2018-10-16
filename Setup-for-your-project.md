# Archive Structure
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

# Setting up the archive 
Every project has a different structure. 
Because you probably do not want to change the whole structure of your projects just to be able to use this archiving program, the aim is to make it as generic as possible.
Nevertheless, some basic assumptions on the project structure have been made.

## An example project
But first, let's see how to set up the archive for a very simple example project.

This hypothetical example project is located in

    /home/path/to/project/

Inside we see the following structure:
    
    .git/                    # everything in here belongs to the project
    build/                   # build system and executables
        build.sh             # builds the executable do-stuff.exe from src/, (could be a makefile or anything else)
        do-stuff.exe         # an executable, (there could be more)
    out/                     # output of do-stuff goes in here
    src/                     # source code
        do-stuff.cpp         # source code for the executable do-stuff.exe
    param/                   # parameters to the executable (the program knows where to look for them)
        parameters.txt
        more-parameters.txt  

Also, somewhere else, there is a directory
   
    /home/path/to/data/     # large data that your program depends on (can be meshes, measurements, ...)
        large-file-a.dat
        large-file-b.dat

where all large data files for this project are stored. 
These could be huge files on the order of GB that you do not want to be under version control and that are even too big to copy them into the archive every time an experiment is archived.
Instead, it is your responsibility to backup these files appropriately, e.g on an external disk or a server.
The archiving program will only store hashes for these files and when an experiment is restored, it will verify the identity of those files by comparing hashes. 
One **major assumption** at this point is that all _input data_ are located somewhere under this one directory. 

## Setting up the project.ini file
The 'project.ini' file is interpreted with the [configparser](https://docs.python.org/3.7/library/configparser.html?highlight=configparser#module-configparser) module. 
### Options
General options go in the section option: 

    [options]
    do-git-checkout = true
    do-build = true
    build-command = ./build.sh

Of course the source code is versioned with git and we set 'do-git-checkout' to 'true' accordingly.

Because the project is written in C++, we need to compile the executable every time the code has changed and therefore set 'do-build' to 'true'.
Our 'build system' is a simple shell script. 
The setting 'build-command=./build.sh' tells the archiving program to execute it every time an experiment is restored. Even for much more complex projects, it is **assumed** that everything can be built with a single command.
This is not a real restriction, because especially for larger projects it is a good idea to have a functioning build system. 

Note how we only specified the path of the build command **relative** to the build directory.
The program will look for this command (and also execute it) in the directory specified by 'build-path'.

This brings us to the section 'paths' which holds all the structure information about the project.
  
### Paths
We set up the 'paths' section in the 'project.ini' file to reflect the project structure. 

    [paths]
    git-path=/home/path/to/project/
    top-path=${git-path}
    build-path=${top-path}build/
    input-data-path=/home/path/to/data/
    output-data-path=${top-path}out/

**Note:** All these paths should be given as **absolute** paths.
The [interpolation syntax](https://docs.python.org/3.7/library/configparser.html?highlight=extendedinterpolation#configparser.ExtendedInterpolation) of the configparser module can(and should) be used to make the project structure more apparent and avoid copy-paste errors.

* 'git-path': The archiving program will perform all git operations(checking out a version, checking if the repo is clean) in this directory
* 'top-path': This is set to the root of the project. In this example, it is identical to the 'git-path', but this need not be the case.  
* 'build-path': The build command is given relative to this directory and also executed from here. Also the main program is executed from here.
* 'input-data-path': Paths to all large input data files are given relative to this directory
* 'output-data-path': All program output lands in this directory. 

We are still not quite ready to go. The archiving program needs to have a list of _parameter files_ and a list of _input data files_. 

