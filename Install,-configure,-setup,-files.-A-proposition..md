As i started to write too many scripts for the same purpose, I was thinking to write some guide lines
I could follow. The issue was with these files examples: install, configure and setup.

The target in short is as follow:
 - setup, is an executable which defines the environment. It is usually sourced within other scripts but can also be called by the command line in order to execute commands with the correct environment.
 - configure, "asks questions" and creates the setup file.
 - install uses configure and setup, plus additional information to install (deploy etc..) the application. In particular it does not requires a preinstalled package.

In details we will have to define the assumptions of each package.