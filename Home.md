1. [Getting started](#getting-started)
 1. [Game set-up](#game-set-up)
 2. [Data collection](#data-collection)
2. [Days](#days)
3. [Vote tallies](#vote-tallies)
4. [Game moderators](#gms)
5. [Players](#players)

# Usage guide

<a name="getting-started" />

## Getting started

After installing the script, go to any thread on the Forums of Loathing and scroll to the bottom of the page. You should find the main interface for the script there, right under the Quick Reply section. To activate the script for a particular thread, click the `Start game` button. You can disable the script for that thread by clicking `Stop game` at any time.

<a name="game-set-up" />

### Game set-up

To use the main features of Forum Mafia Utilities, you need to enter some basic information about the game so that the program can function. To enter these, go to the `Game Configuration` tab to reveal some game-specific options. You can click the `+` by `Game moderators` to enter the GM name(s). A moderator name will be automatically added if you start the game from the first page.

You should also enter the names of all players in the game. You can add players from the `Players` tab. You can add them one by one via the text input field and pressing <kbd>enter</kbd> or clicking the `Add` button, or you can add all players at once by pasting in a list using the `Add from list` button.

<a name="data-collection" />

### Data collection

Important features of this script, namely vote tallies, require game data to work correctly. Once you have a GM name set, the script automatically collects data from each page it sees and saves it locally. You can see how much data the script has collected in the `Memory` tab in the settings panel. Each page is colour-coded by whether the script has data for that page or not: light grey represents complete data, dark grey represents no data, and medium grey represents partial data (meaning that there may have been new posts since the script last saw that page). You can also hover over each page to see its status.

<a name="days" />

### Days

In the `Tally` tab, there is a panel for managing days. Use the `+` button to add a day.

You can then set when the day starts and ends either by entering the post numbers, or selecting the date/time. These are then used to filter out votes from different days when creating tallies.

<a name="vote-tallies" />

## Vote tallies

If you have completed the basic game set-up and collected some game data, you can view vote tallies by going to the `Tally` tab. The generated tally will only be for the selected day and will be based on the boundary points that you specified.

### BBcode tally

After generating a voting tally, you can also get it as BBcode by clicking the `Copy as BBcode` button.

<a name="players" />

## Players

Displayed under the game configuration options is a list of players in the game. **Player names are case sensitive**.

### Management

You can add multiple players at once by clicking `Add from list` and pasting in a player list. Numbering and whitespace *should* be stripped automatically. Alternatively, you can add players one by one by entering the name in the text input field and pressing <kbd>enter</kbd> or clicking the `Add` button.

Player names can be edited by by clicking on their name and entering the new name and pressing <kbd>enter</kbd> or clicking away. Players can be removed by clicking the cross button on the right side of their name.

### Dead players

When players die, they should be marked as such so that vote tallies for future days won't display them. To mark players as dead or alive, click the box next to their name that says `dead` or `alive` to toggle their state of living. You need to specify when they died as well - if they died during the night or were voted out, they died at night. Players generally only count as dying during the day if they were daykilled. To toggle between day/night, click the `day` or `night` box. Click on the box with a number to enter the specific day/night of death.

### Groups

Players can be categorised into groups - by default there are 4 groups: none, innocent, mafia, and AWT. This is mostly used for creating coloured tallies. When a player's affiliation becomes known, whether through their death or some other means, you can change their group by clicking the bar to the left of their name.

You can customise the groups in the `Colours` tab in the settings panel.

### Aliases

You can add aliases for players by clicking the `+` button in the `Aliases` column. Aliases are used by the script to associate two names together. 

Generally, this should only be used in situations in which one players subs out for another. The player currently in the game should be set as the player, and previous players should be set as aliases.

## Fields

### Pages

A list of all pages in the thread is shown at the top. They are coloured based on whether the script has data for that page or not. A light grey signifies a full set of data, a medium grey signifies a partial set of data (meaning that there may have been new posts since you last collected data there), and a dark grey signifies no data. Visiting a page will automatically gather data; you'll want data for every page to have as accurate a voting tally as possible. Do note that no data will be collected unless you have registered a GM name.

## Settings

### General

#### Include unvotes

Toggles whether votes that are no longer active are shown in tallies. This affects both the client-side tally and the BBCode tallies.

#### Show post numbers

Choosing to include post numbers will add a link to the relevant post next to each player's name in BBCode vote tallies.

#### Use colours

When enabled, the tally is coloured according to each player's selected group. This affects both the client-side tally and the BBCode tallies.

#### Minimum percentage score to match names

Value: 0 - 100
Forum Mafia Utilities tries to match votes to known names, even if it's not an exact match. This option allows you to control how strictly names should be matched. At 0, any resemblance will result in a match, while 100 requires the names to match exactly.

#### Night length

How long night lasts. This is used to determine the start time of the next day. The main purpose of this option is to prevent votes meant for the previous day made after night falls from showing up on the wrong day.

#### Keywords

Set the keywords to be recognised as no elimination and no vote respectively.

### Platform

#### Posts per page

This option is used when collecting data from each page and will mess things up if not set correctly. It should be set according to your forum settings.

### Nicknames

Manage persistent nicknames for players.

You can import multiple nicknames from a TallyBot-format nickname.txt file by clicking the `Add from nicknames file` button and pasting the contents of a TallyBot format nickname.txt file.

### Colours

You can add/remove new groups that will persist over games. You can also customise the colours for each group.

The default group, `none`, cannot be removed.

### Memory

A listing of each game managed by Forum Mafia Utilities. As Forum Mafia Utilities uses localStorage to store its data, which generally has a limit of 5 MB per domain on browsers. So for long-term usage you'll need to regularly clear out games that you no longer need.

The `Reset all data` button will reset **all** data associated with the Forums of Loathing domain, along with Forum Mafia Utilities settings (including nicknames and groups). Don't use this unless you have to!

# Roadmap / To-do

To be determined.