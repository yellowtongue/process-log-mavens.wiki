# About

[Poker Mavens](http://www.briggsoft.com/pmavens.htm) is a popular commercial software package for hosting card games online published by [Briggs Softworks](http://www.briggsoft.com/).

The softwre provides administrative functions and hand history information, but if not strictly managing the account balances, understanding exactly what players are up or down in a given session can take some work.

Moreover, some people may be managing a game hosted on a Poker mavens instance, but without access to back end tools.

The script here is meant to address that situation.

# processLogMavens

The Python script processLogMavens.py helps understand session information better by taking in hand history files, looking for player transactions (buying into a table, adding on, leaving a table) and producing summary information about the session. 

`usage: processLogMavens.py [-h] [-c] [-e] [-g FILEGLOB] [-p PASSWORD] [-q] [-r] [file [file ...]]`

`Process Poker Mavens log files and deliver transaction info and player balances.`

`positional arguments:`
  `file                  plain text files of Poker Mavens hand histories to process.`

`optional arguments:`
  `-h, --help            show this help message and exit`
  `-c, --csv             Output CSV content.`
  `-e, --email           Email player results.`
  `-g FILEGLOB, --glob FILEGLOB`
                        `Pass a file-matching pattern for pathname expansion. Process each filename matching the`
                        `expansion.`
  `-p PASSWORD, --password PASSWORD`
                        `Password for email account (me0@mydomain.tld)`
  `-q, --quiet           Run in quiet mode with minimal output.`
  `-r, --roster          Show roster of players known to the script and exit.`

