# Terminology

Module - An interactive unit that helps the user develop some skill

Activity - A module can offer multiple activities, which can be started with various parameters

Routine - A set of activities including parameters

# Use cases

Start up cognibuilder for the first time
1. Start it up
1. Look at the GUI, figure out what it does
1. Try out a module/activity

Try out a module
1. Start it up
1. Try out a module/activity

Put together a practice routine
1. Choose the module and activity

Go through a routine
1. Start it up
1. Select the routine
1. Go

Review progress
1. Click on the progress screen?

Expand functionality
1. Think of something you want it to do
1. Find information about contributing
1. Get information about project and ideas for developing features
1. Write code
1. Get help with problems
1. Test code
1. Do pull request
1. Pull request is evaluated and tested by maintainers
1. Get feedback from maintainers, amend code
1. Pull request accepted

# Functionality

- Do interactive stuff
  - Allow you to choose parameters or start with certain parameters
  - Present stimulus
    - Randomly generated
      - Potentially with uneven distribution of probabilities
    - Potentially influenced by past performance
      - Focus on trouble areas
      - Automatically increase difficulty
  - Give feedback on response
  - Change feedback after a certain time period
  - Run for a certain time or a certain number of cycles  - 
- Save routines
- Track activity
  - Activities performed
  - Results
- Present progress
  - Reports
  - Graphs of activity
  - Goals (must be set somehow)
  - Reminders?

# Architecture

TBD
* Interactive stuff specific to an activity goes into modules
* I/O interfaces go into interfaces
* Need to separate backend, GUI, modules

## Modules

Interactive stuff specific to an activity goes into modules.

Modules appear in the following places:
- The modules dir
- A list of modules that you see when choosing to start one
- The documentation

Modules expose these properties:
- Name and description
- Activities
- Platforms supported

Modules have some internal properties:
- Past performance data (used for generating feedback)

## GUI

Functionality required from the GUI library and the platform
- Simple I/O
  - Text and audio out
  - Keyboard and button presses in
- Persistence
  - Of configuration
  - Activity records
  - Modules
Useful functionality (might not be available on all platforms)
- Asynchronous communication between GUI and processes
- Midi
  - Receive events
- Display staves and scores

# Testing

Start it up, see if it runs

# Unresolved issues, decisions to be made
- Need to investigate displaying a score
- Run this on Android?
- How are modules developed, distributed and installed
  - People are going to want to be able to choose which they have available