# Beginner's Guide to Using This Python Script for Poker Mavens Hand Histories #

The processLogMavens.py script is a tool for summarizing player buy-in and win and loss information across multiple hand histories. But it does not have an interface. You need to run the script on a command line. This guide helps people new to using a script with how to do that.

## What You Need ## 

* Python 3 installed.
* The processLogMavens script downloaded and installed. You can download a ZIP and extract it from the [releases page](https://github.com/yellowtongue/process-log-mavens/releases). Don't worry that the release says this is source code. Since this is a script, the script file is the source code. 
* At least one Hand History file or Tournament results file from Poker Mavens. 
* If you run the Poker Mavens site, you can find those files in the Data Folder, under the HandHistory or TournamentResults files.
* If you play on a Poker Mavens site, you can view Hand History from the table window, and then save that information to a local file.  


## How to Run It ##

You run the processLogMavens.py script from a command line. In Windows, go to the Start menu and type "cmd" to get a command prompt. In MacOS from the Finder go to Applications > Utilities and run "Terminal".

In either OS you will need to know the directory which holds processLogMavens.py and then use the **cd** command to move to that directory.

Tip: On a Windows machine, from the File Explorer window, you can easily open a PowerShell command prompt in your current directory from the File menu at the top of the File Explorer window.

Once you are in a command prompt in the same directory as the processLogMavens.py script, you can run it with this command

`> python processLogMavens.py`

That will tell you that you need to give it a file name. So let's assume you have one copied into that same directory. Type that file name after the script name. 

`> python processLogMavens.py "HH2021-02-01 MyRingGame.txt"`

We use quotes so that the command line understands the file name has a space in it.  

At this point, you should see output like this:

    Options read from processLogMavens.ini
    Email text file specified but unable to open emails.txt
    Files: 1
    Players: 6
    Table Palestra: Processed hands: 105
          Palestra: Earliest hand: 2021-02-03 00:00:20
          Palestra: Latest hand: 2021-02-03 02:28:16

Followed by more detailed information about each of those players.
 

