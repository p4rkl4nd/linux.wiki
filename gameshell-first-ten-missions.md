# GameShell first ten missions walk-through

## Setup
```
 $ sudo apt install gettext man-db procps psmisc nano tree ncal x11-apps wget
 $ wget https://github.com/phyver/GameShell/releases/download/latest/gameshell.sh
 $ bash gameshell
```

## Mission 1

```
Go to the top of the main tower of the castle.

Commands: cd, pwd, ls, gsh check, gsh reset
 $ sudo apt install gettext man-db procps psmisc nano tree ncal x11-apps wget
```

Lets look at the world (directory structure) with the `tree` command.

```
[mission 1] $ tree
.
├── Castle
│   ├── Cellar
│   │   └── barrel_of_apples
│   ├── Great_hall
│   ├── Main_building
│   │   ├── Library
│   │   │   ├── Greek_Latin_and_other_modern_languages
│   │   │   ├── Mathematics_101
│   │   │   └── Merlin_s_office
│   │   │       ├── Drawer
│   │   │       │   └── ink_and_scroll
│   │   │       └── candle
│   │   └── Throne_room
│   │       └── Kings_quarter
│   ├── Main_tower
│   │   └── First_floor
│   │       └── Second_floor
│   │           └── Top_of_the_tower
│   └── Observatory
│       └── star_chart
├── Forest
├── Garden
│   ├── Flower_garden
│   │   └── flowers
│   ├── Maze
│   └── Shed
│       ├── bucket
│       └── wheelbarrow
├── Mountain
│   └── Cave
│       └── cauldron
└── Stall

23 directories, 10 files
```

Ok, now that we know where the `Top_of_the_tower` is, let's go there (change directory).

```sh
[mission 1] $ cd Castle/Main_tower/First_floor/Second_floor/Top_of_the_tower
[mission 1] $ gsh check

Congratulations, mission 1 has been successfully completed!
...
```

From now on I'll be leaving out the `gsh check` command. 


## Mission 2

```
Go the castle's cellar.

Commands: cd -, cd .., pwd
```

```sh
[mission 2] $ cd   # Go back to the games 'home' directory.
[mission 2] $ cd Castle/Cellar
```

## Mission 3

```
Go back to the starting location and then go to the throne room using only two commands.        

Commands: cd, cd LOCATION/LOCATION/LOCATION
```

```sh
[mission 3] $ cd   # Go back to the games 'home' directory.
[mission 3] $ cd Castle/Main_building/Throne_room   # Go directly to the Throne_room director.
```

## Mission 4

```
Build a "Hut" in the forest, and then build a "Chest" in the hut.
Commands: mkdir
```

```sh
[mission 4] $ cd   # Go back to the games 'home' directory.
[mission 4] $ cd Forest
[mission 4] $ mkdir Hut
[mission 4] $ cd Hut
[mission 4] $ mkdir Chest
```

## Mission 5

```
Go back to the cellar and get rid of all the spiders. Leave the bats alone: they appear on the castle's coat of arms and are said to confer luck.

Commands: rm FILE1 FILE2
```

```sh
[mission 5] $ cd   # Go back to the games 'home' directory.
[mission 5] $ cd Castle/Cellar
[mission 5] $ ls
[mission 5] $ rm spider_1 spider_2 spider_3
```

## Mission 6

```
Collect all the coins that you can find in the garden in front of the castle, and put them in your chest in your hut in the forest.

Commands: mv FILE1 FILE2 FILEn, ~
```

```sh
[mission 6] $ cd Garden  # Go 'into' the Garden directory.
[mission 6] $ ls         # Look for coins
[mission 6] $ mv coin_1 coin_2 coin_3 coin_4 coin_5 ~/Forest/Hut/Chest  # Move coins, use the ~ to refer to the home directory.
```

## mission 7

```
Collect all the coins hidden in the garden in front of the castle, and put them in your chest (in your hut in the forest).

Commands: ls -A, Tab, Tab-Tab
```

```sh
[mission 7] $ cd   # Go back to the games 'home' directory.
[mission 7] $ cd Garden
[mission 7] $ ls -A   # Look for `hidden` coins (filename starts with a .)
[mission 7] $ mv .####_coin_1 .####_coin_2 .####_coin_3 ~/Forest/Hut/Chest # Use the tab key to expand the numbers (####) in the filename.
```

## Mission 8

```
Get rid of all the spiders that are crawling in the cellar. Again, do not do not disturb the bats.

Commands: *, ? # Shell Patterns/Wildcards
```

```sh
[mission 8] $ cd  # Go back to the games 'home' directory.
[mission 8] $ ls Castle/Cellar
[mission 8] $ rm Castle/Cellar/*_spider_*
```

## Mission 9

```
The spiders are getting clever: they found a way to hide.
Get rid of all the spiders that are hiding in the cellar without disturbing the bats.

Commands: *, ?, . # Shell Patterns/Wildcards and 'Hidden' files
```

```sh
[mission 9] $ cd  # Go back to the games 'home' directory.
[mission 9] $ ls -A Castle/Cellar
[mission 9] $ rm Castle/Cellar/.*_spider_*
```

## mission 10

```
You have taken a fancy to the four standards in the great hall of the castle. As stealing them would not go unnoticed, put a copy (same name, same content) of each in your chest.

Commands: cp FILE DIRNAME
```

```sh
[mission 10] $ cd  # Go back to the games 'home' directory.
[mission 10] $ cp Castle/Great_hall/standard_* ~/Forest/Hut/Chest
```