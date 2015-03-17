So you want to help us develop Argentum Age? Maybe you want to add cards, develop scenarios and campaign maps, add some artwork and special effects, or any or all of the above? You've come to the right place to learn how.

We assume you know the basics of editing text files, and how to use github. If you don't please ask for help.

# Getting setup to develop

## Windows users

You have probably downloaded the Windows binary (from http://theargentlark.com/david/citadel-setup.exe) right? If you haven't, get that now. This binary is configured to automatically update the Anura engine which Argentum Age is based on AND update all the Argentum Age content files every time it is run.

Updating the Anura engine is good, but if you want to develop you don't want it to update the Argentum Age content files. Instead you want to download the content files from git and then edit them yourself at your leisure and update them from git yourself when ready.

To do this, go to the location of your Argentum Age ("Citadel") install, and edit the file **master-config.cfg**. In this file you will see a list of arguments including "--module=citadel" change this to "--module=citadel_dev". (You can choose any name you want, just make it different. We'll leave the 'citadel' module alone and download your development copy into a different location).

You'll also see an argument "--auto-update-module". Remove this argument. Leave the "--auto-update-anura"  argument as this is what keeps Anura itself updating and there is probably no reason for you to build Anura yourself, you can just rely on the updates.

Now, get the Argentum Age module from https://github.com/davewx7/Citadel -- make sure you switch to the **trunk** branch. That's what we're doing active development on. Do not get the 'master' branch. 

You want to sync the module to under your install, [install location]\modules\citadel_dev (or a different name to citadel_dev if you chose something different above).

Once you've done this you are good to go! When you run the binary it should be using the data under the citadel_dev directory. You can start editing the files and making changes!

## Mac users

We don't currently have auto-updating of Anura binaries for Mac working the way we do for Windows users. You can choose between building Anura yourself, or getting binaries that are built by our builbot.

To build Anura yourself, consult these instructions (it talks about Frogatto, another game using the Anura engine, the steps are the same): https://github.com/frogatto/frogatto/wiki/Compiling-Frogatto-on-Mac-OS-10.8-or-10.9

Alternatively you can just use the binary available at http://theargentlark.com/david/ArgentumAge-OSX.zip. However, currently you will have to update this binary periodically (whenever we update it).

Next, you will want to get the Argentum Age game files from Git. You can get them from here: https://github.com/davewx7/Citadel -- make sure to switch to the trunk branch, not the default master branch. Sync these files to [Anura install location]/modules/citadel_dev

Then you want to tell Anura that citadel_dev is the module you want to run. To do this, edit the master-config.cfg file in the install, and add to the "arguments" a "--module=citadel_dev" argument (removing any existing --module argument). Also remove any "--auto-update-module" directory since we don't want to do automatic updates when developing.

Now when you run the Anura binary it should run with the Citadel development files you synced from git. You're ready to develop.

## Linux users

Sync anura from https://github.com/anura-engine/anura switch to the trunk branch. Sync citadel from https://github.com/davewx7/Citadel and put it under [anura location]/modules/citadel switch it to the trunk branch as well.

Build anura by using 'make'. You may need to install some dependencies.

Run the game with **./anura --module=citadel**

# Development process

## Architecture overview

When you start Argentum Age, it connects to the Argentum Age **matchmaking servers**. These servers are responsible for keeping track of your account progress, letting you chat, and arranging for multiplayer games to take place.

If you start a multiplayer game of Argentum Age, a **game server** is started and the clients connect to it. It arbitrates moves.

However, if you start a campaign game vs the AI, an **internal game server** on your local machine is started and you play on that. This means that if you edit most data files and game rules locally they will show up in local games against the AI without any problems. This makes it very convenient to develop without having to run your own matchmaking server or game server.

If you e.g. change the rules of a card (say by editing cards-blood.cfg the file containing all Entropia cards) it will show up in your local games though not if you play an online game against someone.

Likewise you can edit campaign scenarios, and make most other modifications without worrying about the matchmaking or game servers at all.

** Important files

Here are some important files under the Citadel module:

 * data/cards-food.cfg, cards-blood.cfg, etc. These contain all the card definitions for the different schools.
 * data/campaign-map.cfg: This contains the configuration of the 'world map' with all the map locations on it.
 * data/campaign-*.cfg: Each one of these files contains a single 'campaign'. That is the set of scenarios at a location
 * data/classes/*.cfg: This contains most of the **rules logic** of Argentum Age. All the game rules are implemented in here. In particular, game.cfg, card.cfg, player.cfg, and creature.cfg contain all the game rules.
 * data/objects/*.cfg: This contains most of the **presentation logic** of Argentum Age. It uses information from the classes to present the UI to the user.