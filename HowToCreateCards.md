Argentum Age makes it easy to create new cards, using a flexible system which allows a broad range of cards to be created.

## Getting Started

To create your own cards, get setup with access to Argentum Age's data folder. You can follow the GettingStartedAsADeveloper guide to learn how to do this.

## Overview

Cards are defined in text files, found in the data/ folder. These files include,

 * cards-blood.cfg -- the core set collection of Entropia cards.
 * cards-gold.cfg -- the core set collection of Materia cards.
 * cards-scrolls.cfg -- the core set collection of Minerva cards.
 * cards-faith.cfg -- the core set collection of Aether cards.
 * cards-food.cfg -- the core set collection of Gaea cards.

To begin with you can open one of these files in a text editor and look around it to become familiar with it. Search for some of your favorite cards to see how they are defined. 

## A minimal creature card

Let's get started by defining a minimal creature card and seeing how we can test it in-game. In cards-gold.cfg add the following entry:

```
	"Example Warrior": {
		name: "Example Warrior",
		type: "creature",
		portrait: "mercenary.png",
                hue_shift: 0.5,
		cost: 3,
		school: "@eval MATERIA",
		creature: {
			attack: 5,
			life: 5,
		}
	},
```

If you save your file, start the game, start a map, you can press ctrl+d to open the debug console and type this command:

```
debug_card('Example Warrior')
```

You will draw an instance of the card into your hand. This is the best and easiest way to test a card you have created.

Let's step through the attributes and their meaning:

```
	"Example Warrior": {
		name: "Example Warrior",
```

The name must match with the key you gave above. This name is used both to identify the card in code and is the name that will be displayed to the player.

```
		type: "creature",
```

The type of the card. This is either "creature" or "spell". (Lands use "creature").

```
		portrait: "mercenary.png",
                hue_shift: 0.5,
```

This defines the portrait the card uses. The portrait must exist in the images/portrait/card-size folder.

The hue_shift parameter is an optional parameter that shifts the hue of the image. It isn't normally used for 'final' cards but is very useful if you want to add a new card and simply use an existing image from the game temporarily. Here we use the Mercenary's image but shift the hue so our new Example Warrior card looks distinct from the Mercenary card. Our eventual plan would be to add a example-warrior.png and remove the hue shift.

```
		cost: 3,
		school: "@eval MATERIA",
```

The mana cost and school of the card

```
		creature: {
			attack: 5,
			life: 5,
		}
```

The creature section is found only in cards with type "creature" and contain all the attributes that are specific to creatures. The bare minimum is attack and life, though there are plenty more possible attributes.

## A minimal spell card

A spell card is trickier than a basic creature card because it has to *do something* when it is cast -- let you draw cards, let you kill a creature, let you move creatures. Something. As an example we are going to create a sample 
