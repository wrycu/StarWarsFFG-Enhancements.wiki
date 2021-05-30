Star Wars FFG Enhancements is intended to bring quality of life enhancements to the [Foundry system](https://github.com/StarWarsFoundryVTT/StarWarsFFG).

# Overview
This module contains a collection of features.  Any feature which doesn't require a positive user action to trigger can be disabled via settings.

# Intro Creator
The Intro Creator makes it easy to create a Star Wars [intro crawl](https://github.com/KasselLabs/StarWarsIntroCreator).

To create (or launch) a crawl:

1. select the Enhancements tab from within any scene ![](https://i.imgur.com/xX0cESl.png)
1. select the `Opening Crawl` button ![](https://i.imgur.com/H2N7qPd.png)
1. Follow the user interface to create an intro crawl (from the template Journal entry)
1. Select an entry from the list and press `Launch`
1. Enjoy your intro crawl :)
![](https://i.imgur.com/ywP4Woz.png)

# Shop Generator
We've included a shop generator heavily inspired by https://www.swrpg-shop.com/ with the aim to integrate it into the Foundry environment.  The shop uses shopping rules found in the Core Rule Book to determine the inventory - that is, items are rolled for by a PC and the difficulty / type of check used is configured based on rarity and legality of items.  

The shop generator has these features:
* GMs can populate inventory with randomly selected items from the world
* GMs can drag-and-drop specific items into the inventory
* GMs can customize the shop configuration, e.g. a weapons shop in the outer rim or a general shop in the core
* It auto-calculates prices of items based on options selected
* Players can peruse the shop on their own
* Players can purchase items, which generates a chat message and automatically moves the item out of the shop's inventory and into theirs

To create a shop:
1. Create an actor of type `Character`
1. Select `Sheet` (NOT sheet options)
1. Swap "This Sheet" to `ffg-sw-enhanced-vendor` (make sure not to update "default sheet" or you're in for a bad time)
1. Save the sheet
1. Click the refresh button next to "Store Inventory" and select your options
    * Note that the "Player Character" selected will be used to roll for candidate items for the shop

![](https://i.imgur.com/82nZPWI.png)

![](https://i.imgur.com/rClHP5S.png)

# Bounty & Datapad creator
The module also supports easily-created Bounty and Datapad journal entries which you can edit the text of - styling is automatically applied after-the-fact.

1. select the Enhancements tab from within any scene ![](https://i.imgur.com/xX0cESl.png)
1. Select the Datapad and Bounty creator ![](https://i.imgur.com/99699Uc.png)
1. Select `Datapad` or `Bounty`
1. Click "Create"

Datapad:

![](https://i.imgur.com/UCLNAUR.png)

Bounty:

![](https://i.imgur.com/0xgHE9I.png)

# Automatic attack animations
Automatic animations and sounds can be played when an attack roll is detected. This requires the attacker have their own token selected and their target targeted (players can double right click to target).  The sounds and animations are configurable per skill via the settings, and a warning is flashed if the conditions are not met.

This feature can be turned off via the settings.

# Automatic combat re-namer
This feature replaces the Macro written by @wrycu in the wiki with module-level support.  Whenever a token is added to combat, they are automatically renamed to `PC` or `NPC` (which is determined by the token Disposition being friendly or hostile).

This feature can be turned off via the settings.

# Dice spending tips
New players may not be sure how to spend things such as advantage or threat.  This feature provides a button which provides spending tips based on the results of the roll.  Note that only the GM may click the button, despite it being visible to everyone.

This feature can be turned off via the settings.

![](https://i.imgur.com/etanCne.png)

![](https://i.imgur.com/jdr4nL0.png)

You may specify custom content for the dice result spending tips by populating a Journal with the name specified in the settings with JSON representing the tips to provide ([example](https://github.com/wrycu/StarWarsFFG-Enhancements/blob/main/content/dice_helper.json)).  Due to various constraints, this is now required for non-English support. The Journal contents **should be on a single line** and should follow this format:
```json
{
    "cool": {
        "su": [
            {
                "text": "this is the text that will be sent if the check has at least 1 uncancelled success",
                "required": 1
            },
            {
                "text": "this text will also be sent if there is at least 1 uncancelled success",
                "required": 1
            }
        ],
        "fa": [
            {
                "text": "this is the text that will be sent if the check has at least 1 uncancelled failure",
                "required": 1
            }
        ],
        "ad": [
            {
                "text": "this is the text that will be sent if the check has at least 2 uncancelled advantage",
                "required": 2
            }
        ],
        "th": [
            {
                "text": "this is the text that will be sent if the check has at least 3 uncancelled threat",
                "required": 3
            }
        ],
        "tr": [
            {
                "text": "this is the text that will be sent if the check has at least 1 triumph",
                "required": 1
            }
        ],
        "de": [
            {
                "text": "this is the text that will be sent if the check has at least 1 despair",
                "required": 1
            }
        ],
    },
    "astrogation": {}
}
```

# Add status to tokens with the `Adversary` token
Some GMs find it difficult to track which actors have `Adversary`.  This feature automatically sets a token status if the `Adversary` talent is present.

This feature can be turned off via the settings.

![](https://i.imgur.com/CLI7Ap7.png)

# Strain combat reminder
Sends to the chat the strain PCs had when they entered combat. Used for a house rule by @wrycu wherein PCs can't recover more strain than they began a combat with.

This feature can be turned off via the settings and defaults to off.

![](https://i.imgur.com/iFganQn.png)