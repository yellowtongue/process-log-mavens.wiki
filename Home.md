# About

[Poker Mavens](http://www.briggsoft.com/pmavens.htm) is a popular commercial software package for hosting card games online published by [Briggs Softworks](http://www.briggsoft.com/).

The PokerMavens software provides administrative functions and hand history information, but if not strictly managing the account balances, understanding exactly what players are up or down in a given session can take some work.

Moreover, some people may be managing a game hosted on a Poker mavens instance, but without access to back end tools.

The script here is meant to address that situation. If you are unfamiliar with using scripts, check the [Beginner's Guide](https://github.com/yellowtongue/process-log-mavens/wiki/Beginner's-Guide) for this script.

# processLogMavens

The Python script processLogMavens.py helps understand session information better by taking in hand history files, looking for player transactions (buying into a table, adding on, leaving a table) and producing summary information about the session. 

`usage: processLogMavens.py [-h] [-c] [-e] [-g FILEGLOB] [-o OUTPUTPLAYER] [-p PASSWORD] [-q] [-r] [-s] [file [file ...]]`

# Support for Tournament Results Files

The primary purpose of the script is to process hand history information to summarize transactions. 

Starting with version 0.8 it is possible to also pass in a Tournaments Result file. Noe this NOT the hand history from a tournament, but the TR* file artifact that Poker Mavens produces at the end of the tournament. 

Initial support includes information on buy-in + entry fee, rebuys, and bounties. Not yet supported are entries via ticket, tickets as prizes, or tournament bonus prizes. 

# External Configuration

Although the python script is completely self-contained, it will look for an INI file for configurable options (mostly related to CSV output and email configuration if using the email option to send player updates).

By default the INI is expected to have a name processLogMavens.ini and be found in the same directory where the script is executed.

A sample INI file is provided. 

## Specifying Email Addresses for Players

In particular, there is a setting for **RosterFile** which specifies where to find the dictionary of ScreenNames and their corresponding email addresses. This powers the email capability and indicates to the script where to send specific player updates. The Roster file should be in JSON format. A sample roster.json file is provided.

There is a second setting for **EmailExportFile** that can be used in addition to, or instead of, the JSON roster file. EmailExportFile specifies a plain text file where each line contains a single ScreenName and email in the following format, angle brackets included:

ScreenName &lt;email&gt;

This is the format produced by Poker Mavens when using the "Export > Email with Names" option from the Accounts tab.

The logical order is as follows:

1. The script starts with whatever is configured in the resolvedScreenNames dictionary in the script
2. If RosterFile is specified, the script overwrites resolvedScreenNames with the JSON contents of the RosterFile
3. If EmailExportFile is specified, the script reads the file one line at a time, and either replaces the email specified for the ScreenName if it already exists in resolvedScreenNames, or adds a new one

So the EmailExportFile can be used in combination with RosterFile. It is a merge and append system rather than replace.

An easy test for what the script knows about email address is to use the --roster or -r switch on the command line. That just outputs the roster with email information and exits.