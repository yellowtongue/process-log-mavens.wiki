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

For a general guide on Windows command prompt usage, see this page: [How to use the Windows command line](https://www.computerhope.com/issues/chusedos.htm)

For a general guide on the MacOS Terminal, see this page: [How to use the terminal command line in macOS](https://macpaw.com/how-to/use-terminal-on-mac)

In either OS you will need to know the directory which holds processLogMavens.py and then use the **cd** command to move to that directory.

Tip: On a Windows machine, from the File Explorer window, you can easily open a PowerShell command prompt in your current directory from the File menu at the top of the File Explorer window.

Once you are in a command prompt in the same directory as the processLogMavens.py script, you can run it with this command

`> python processLogMavens.py`

That will tell you that you need to give it a file name. So let's assume you have one copied into that same directory. Type that file name after the script name. 

`> python processLogMavens.py "HH2021-02-03 MyRingGame.txt"`

We use quotes so that the command line understands the file name has a space in it.  

At this point, you should see output like this:

    Options read from processLogMavens.ini
    Email text file specified but unable to open emails.txt
    Files: 1
    Players: 6
    Table MyRingGame: Processed hands: 105
          MyRingGame: Earliest hand: 2021-02-03 00:00:20
          MyRingGame: Latest hand: 2021-02-03 02:28:16

Followed by more detailed information about each of those players.
 
You can specify more than one file. So for instance, if your session runs overnight, and you are grabbing hand history from the Mavens directory then that session will be split into two files. Just list as many files as you have on the command line. For example,

`> python processLogMavens.py "HH2021-02-03 MyRingGame.txt" "HH2021-02-02 MyRingGame.txt" `

Will produce this kind of output:


    Options read from processLogMavens.ini
    Email text file specified but unable to open emails.txt
    Files: 2
    Players: 7
    Table MyRingGame: Processed hands: 211
          MyRingGame: Earliest hand: 2021-02-02 21:02:47
          MyRingGame: Latest hand: 2021-02-03 02:28:16

Note that it does not matter what order you pass in the files. The script uses time in the hand history information to sort and organize. Likewise you can have overlapping files. If two different players pass you hand histories, one from the start of the night, who left early, and another who arrived late, but there was some overlap, the script knows not to count the same hand twice.

Lastly, if you have a lot of files you may want to use a wildcard. On MacOS, just use the wildcard, and the command line will do the work of expanding the wildcard and passing the script the right file names. On Windows, you will need to use the **-g** option or switch to indicate you are passing a glob to the script, like so:

`> python processLogMavens.py -g HH* `

That will tell the script to process every file in the current directory that starts with **HH**.

## Important Options ##

There are other options besides the **-g** option to allow for wildcards on Windows. For a full list of them and what they do, try the help command:

`> python processLogMavens.py -h`

That will list all the options and what they do. 

Here are some good ones to know. 

### CSV Output ### 

Using the **-c** option in conjunction with passing in file names will output CSV (comma separated value) files for you. CSV files can then be opened in spreadsheet programs like Microsoft Excel or Google Sheets to make it easy to work with organized player data.

`> python processLogMavens.py -c "HH2021-02-03 MyRingGame.txt" "HH2021-02-02 MyRingGame.txt" `

The output will end with lines like these:

    CSV content written to gamelog.csv
    CSV balance content written to balances.csv

That indicates that the script produced two CSV files. The CSV content is a listing of all player activity (sitting down, buying in, standing up). 

The CSV balance file just thas one line for each player seen in the files. It is the summation of all activity, with an indication if they are "up" or "down" for the hands processed. 

### Quiet Output ### 

If you are processing a lot of files with a lot of players, then the output can be long. Especially if you are going to use the CSV output anyway. In that case, the **-q** option will make the output relatively quiet.

`> python processLogMavens.py -q -c "HH2021-02-03 MyRingGame.txt" "HH2021-02-02 MyRingGame.txt" `

Gives output like:

    Options read from processLogMavens.ini
    Email text file specified but unable to open emails.txt
    Files: 2
    Players: 7
    Table MyRingGame: Processed hands: 211
          MyRingGame: Earliest hand: 2021-02-02 21:02:47
          MyRingGame: Latest hand: 2021-02-03 02:28:16

    Net balance: 0.00
    CSV content written to gamelog.csv
    CSV balance content written to balances.csv
 
Note the order of the carious option flags does not matter.