Here is an overview of all available command line options

## -help / -?
Shows an overwiew of all command line options, just like this wiki

## -reset
Resets all settings to their default, in case you messed something up

## -noUpdate <true|false>
Toggle automatic update check on startup

## -devUpdates <true|false>
Toggle automatic update checking for development versions.

These are used for me to test new, undocumented, experimental features which may corrupt your liveries, always back up your liveries before running a dev build. If you want to help me with testing new features, this is the way to do so.

## -maxGameLiveries <count>
Change the number of in-game liveries the tool supports.

From testing it became obvious, that 255 seems to be a hard limit in-game, so <count> can range from 30 to 255, anything else will revert the count to 30 (the default value)