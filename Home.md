# About

[Poker Mavens](http://www.briggsoft.com/pmavens.htm) is a popular commercial software package for hosting card games online published by [Briggs Softworks](http://www.briggsoft.com/).

The softwre provides administrative functions and hand history information, but if not strictly managing the account balances, understanding exactly what players are up or down in a given session can take some work.

Moreover, some people may be managing a game hosted on a Poker mavens instance, but without access to back end tools.

The script here is meant to address that situation.

# processLogMavens

The Python script processLogMavens.py helps understand session information better by taking in hand history files, looking for player transactions (buying into a table, adding on, leaving a table) and producing summary information about the session. 

`usage: processLogMavens.py [-h] [-c] [-e] [-g FILEGLOB] [-p PASSWORD] [-q] [-r] [file [file ...]]`

# External Configuration

Although the python script is completely self-contained, it will look for an INI file for configurable options (mostly related to CSV output and email configuration if using the email option to send player updates).

By default the INI is expected to have a name processLogMavens.ini and be found in the same directory where the script is executed.

A sample INI file is provided. 

In particular, there is a setting for RosterFile which specifies where to find the dictionary of ScreenNames and their corresponding email addresses. This powers the email capability and indicates to the script where to send specific player updates. The Roster file should be in JSON format. A sample roster.json file is provided.
