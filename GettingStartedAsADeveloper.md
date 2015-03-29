So you want to help us develop Argentum Age? Maybe you want to add cards, develop scenarios and campaign maps, add some artwork and special effects, or any or all of the above? You've come to the right place to learn how.

We assume you know the basics of editing text files, and how to use github. If you don't please ask for help.

# Getting setup to develop

## Windows users

You have probably downloaded the Windows binary (from http://theargentlark.com/david/ArgentumAge-setup.exe) right? If you haven't, get that now.

Next you want to locate the directory that the Argentum Age game rules are synced to. This should look something like User\(your username)\AppData\Roaming\citadel\dlc\citadel

This directory is automatically updated, and we don't want to interfere with that, but we can put another set of game rules in a parallel directory. So, sync the citadel github at https://github.com/davewx7/Citadel into  User\(your username)\AppData\Roaming\citadel\dlc\citadel_dev -- i.e. exactly the same but just with a citadel_dev instead of citadel on the end. You can look inside the directories and make sure the file structures inside citadel and citadel_dev are similar, they should be.

You now have two alternative versions of the game on your system, one automatically syncing with the latest user version and one from github. Now to tell the game to load from the citadel_dev directory. To do this you want to go to the folder you installed Argentum Age into and find the **master-config.cfg** file. When you open this, at the very end of the arguments line you should see "--module=citadel". Change this to "--module=citadel_dev". It is very important you only change the LAST occurrence of this in the line, after the "--args". Leave the rest untouched.

Now when you run Argentum Age it will use your citadel_dev folder, and you can modify files in this folder, sync from Github and develop as normal!

## Mac users

You should have gotten Argentum Age from http://theargentlark.com/david/ArgentumAge-OSX.zip -- and would have unzipped it into an ArgentumAge-OSX.app application.

Locate the directory that Argentum Age's game rules are synced into. It should be something like ~/Library/Application Support/citadel/dlc/citadel -- this folder holds all the Argentum Age data. It gets automatically synced when you run Argentum Age and we don't want to interfere with this. What we want to do is create a parallel directory which contains the same data, but synced from the Argentum Age github repository at https://github.com/davewx7/Citadel

Sync the repository to ~/Library/Application Support/citadel/dlc/citadel_dev -- the exact same path just with an extra _dev on the end.

Now we just have to tell Argentum Age to load this folder when it starts up. Edit ArgentumAge.app/Contents/Resources/master-config.cfg and change the very LAST argument that says "--module=citadel" to "--module=citadel_dev" -- leave the other similar arguments untouched.

This changes the game to use your citadel_dev directory when you run it. You are now ready to develop.

## Linux users

Sync anura from https://github.com/anura-engine/anura . Sync citadel from https://github.com/davewx7/Citadel and put it under [anura location]/modules/citadel

Build anura by using 'make'. You may need to install some dependencies.

Run the game with **./anura --module=citadel**

# Development process

## Architecture overview

When you start Argentum Age, it connects to the Argentum Age **matchmaking servers**. These servers are responsible for keeping track of your account progress, letting you chat, and arranging for multiplayer games to take place.

If you start a multiplayer game of Argentum Age, a **game server** is started and the clients connect to it. It arbitrates moves.

However, if you start a campaign game vs the AI, an **internal game server** on your local machine is started and you play on that. This means that if you edit most data files and game rules locally they will show up in local games against the AI without any problems. This makes it very convenient to develop without having to run your own matchmaking server or game server.

If you e.g. change the rules of a card (say by editing cards-blood.cfg the file containing all Entropia cards) it will show up in your local games though not if you play an online game against someone.

Likewise you can edit campaign scenarios, and make most other modifications without worrying about the matchmaking or game servers at all.

## Important files

Here are some important files under the Citadel module:

 * data/cards-food.cfg, cards-blood.cfg, etc. These contain all the card definitions for the different schools.
 * data/campaign-map.cfg: This contains the configuration of the 'world map' with all the map locations on it.
 * data/campaign-*.cfg: Each one of these files contains a single 'campaign'. That is the set of scenarios at a location
 * data/classes/*.cfg: This contains most of the **rules logic** of Argentum Age. All the game rules are implemented in here. In particular, game.cfg, card.cfg, player.cfg, and creature.cfg contain all the game rules.
 * data/objects/*.cfg: This contains most of the **presentation logic** of Argentum Age. It uses information from the classes to present the UI to the user.