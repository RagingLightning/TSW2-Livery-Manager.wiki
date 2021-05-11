**To use command line options, you Shift+Right click on some empty space in the explorer window of the folder where TSW2LM.exe is, select either "Open Command Prompt here" or "Open Powershell here" and type in ".\TSW2LM.exe" followed by the options**

Here is an overview of all available command line options

## -help / -?
Shows an overwiew of all command line options, just like this wiki

## -reset
Resets all settings to their default, in case you messed something up

## -debug
Enables more detailed debug logging useful for error-tracking. It will create an additional log file TSW2LM_debug.log in the current working directory

## -noUpdate <true|false>
Toggle automatic update check on startup

## -devUpdates <true|false>
Toggle automatic update checking for development versions.

These are used for me to test new, undocumented, experimental features which may corrupt your liveries, always back up your liveries before running a dev build. If you want to help me with testing new features, this is the way to do so.

## -maxGameLiveries <count>
Change the number of in-game liveries the tool supports.

From testing it became obvious, that 255 seems to be a hard limit in-game, so <count> can range from 30 to 255, anything else will revert the count to 30 (the default value)