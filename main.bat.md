This is the main batch file. Run this.

## The file in detail, in order:  
1. `@echo off`  
This is run to ensure that the command doesn't show up/get echoed into the command prompt.  
2. `cls`  
This is run to clear the trace of the last command.  
3. `echo Have you right clicked the file and clicked "Run As Administrator?" Have you run this script as administrator another way?`  
This is run to tell the user that this batch file needs to be run as an administrator to work.  
4. `echo If not, exit this script. Otherwise, press enter.`  
This lets the user know the he/she can exit if he needs/wants to. If the user doesn't need/want to exit, the user knows that he can continue.  
5. `pause`  
This allows the user to continue, or exit.  