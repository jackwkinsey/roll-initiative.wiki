# Roll Init Design Document

## Overview

The [RollInit](https://rollinit.xyz) app allows users to create, manage, and run encounters for their various **Dungeons & Dragons**™ 5th edition campaigns.

## Key Concepts

A **user** is a person that has created an account on the app and can view, create, manage, and run any encounters they have created for their campaigns.

For the purposes of the app, a **campaign** is simply a construct to help organize encounters. A campaign consists of the player characters (PCs) who are participating along with any non-player characters (NPCs) that may partake in battles (i.e. encounters). A user may create many campaigns to help organize their PCs, NPCs, and encounters. PCs & NPCs may belong to many unique campaigns.

An **encounter** is simply a list of any PCs, NPCs, and monsters taking part in the encounter.

A **bestiary** is a group of monsters that the user has created. Monsters from the user's bestiary can be added to encounters created by the user. A monster can be public or private if the user would like to share their creations with other users.

## Encounters

A user can start an encounter by manually entering or auto-rolling initiative for any participating characters/monsters and then clicking a "Start Encounter" button.

Running the encounter shows the user the order in which all characters and monsters act. The first character or monster to act is set as the active entity. When the active entity is done with their turn, the user can hit the "Next" button to proceed to the next character's or monster's turn. Once the last entity has taken their turn, clicking "Next" will reset the active entity to the first participant in the list that is still alive and increment the Round counter.

The list of participants will also show basic information about each character or monster. Clicking on an NPC or monster will show their associated stat block as well. For PCs, the user can see basic information like their current & max HP, movement speed, passive perception, and armor class.

While viewing a stat block for an NPC or monster, the user can perform any actions from the stat block (e.g. perform saving throws, attacks, roll for damage on hit, etc).

## Bestiary

A user can create their own custom bestiary of monsters and NPCs to use in encounters. A monster or NPC entry in the bestiary consists of the following:

- An Image & Name
- A Stat Block
- Ability List
- Additional Notes & Lore