## Contents

* [Introduction](#introduction)
* Structure of the Map
	* AIRegions
	* MultiRegions
	* Map Objects (Units, Cities, Resources)
* Pathfinding
* Heat Map for Movement
* Movement maps for various move types
* [Creating the EOSAI Interface (For Game Developers)](#creating-the-eosai-interface-for-game-developers)

## Introduction

The Maps system is used for pathfinding and also for figuring out which areas are vulnerable.

Below is an example of a map.  The left image is the 'normal view' of the map.  The right image shows AIRegions (each colored area is an AIRegion).

![](http://i.imgur.com/E4MBYXd.png)

EOSAI does two things with the map: pathfinding and identifying vulnerable regions.

Pathfinding

The pathfinding system has to take several factors into account when running calculations.  The system wants to minimize the amount of time it takes to move from point A to point B.  However, the pathfinding system may also want include other factors as well, including: avoiding enemy units and avoiding being seen by enemies.

Region Evaluation

The map system is used to figure out what regions are vulnerable (this means identifying regions controlled by the AI that are vulnerable to invasion, and identifying enemy-controlled regions that are vulnerable to AI invasion).

#### Creating the EOSAI Interface (For Game Developers) ####

The EOSAIInterface class must convert the game map into an AIRegion map. An AIRegion is a small section of the map (note: the sections shouldn't be too small or too big, more on that later).

The mapping system requires several things:

* Each part of the map must belong to an AIRegion.  (In other words: there should never be a situation where a unit, city, etc exists on the map, but can't be resolved to an AIRegion.  The AI cannot find a pathway between two map-objects that aren't inside AIRegions.)
* The AIRegions must be linked together so the AI knows what regions connect to which regions (i.e. Region A is adjacent to Region B), and include a distance between them.
* Each AIRegion should have the same terrain.  In other words: a region might a "water" or "forest" or "plains".  An AIRegion can't contain both forest+water or even forest+plains.  This is important for figuring out pathways because the pathway calculated for a ground unit is different than a pathway calculated for ships.  If a tank can't move through forests, then it won't be allowed to move through any AIRegions designated as "forest".


