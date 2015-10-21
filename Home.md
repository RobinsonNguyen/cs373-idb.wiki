Welcome to the cs373-pokemon wiki!

Title:
--------------------------------------------------------------------------------------------------------------
Group Name: Pokemasters  
Group Members: Tucker Long, Robinson Nguyen, Joao Marcos Eloy, David Toth, Brett Kercher

Introduction:
--------------------------------------------------------------------------------------------------------------
What is the problem?  
What are the use cases?  
Our domain is pokemasters.me. We wanted to make a better information look up for pokemon games by making existing websites easier to read and more user friendly.

**Design:**
==============================================================================
## API

## Models
We currently have three models: 
 * Pokemon
 * Moves
 * Locations

------

#### Pokemon
The Pokemon model has several attributes including:
* Name
* Pokedex Entry Number
* Type
* Stats
* Egg Group
* Evolution Information
* Moves
* Locations.

##### Name
Each Pokemon has a unique name.

##### Pokedex Entry Number
This is the pokemon’s identification number in the national pokedex. It ranges from 1 all the way to 721. We also use this number for the pokemon’s unique identification number, since no two pokemon can share the same pokedex ID.

##### Type
The type of a Pokemon is the element that the pokemon identifies with. There are 18 different types: Normal, Flying, Fighting, Poison, Ground, Rock, Bug, Ghost, Steel, Fire, Water, Grass, Electric, Psychic, Ice, Dragon, Dark, and Fairy. The type of the Pokemon helps determine which moves a Pokemon can learn, as well as the Egg Groups that the Pokemon belongs to. Each Pokemon can either have one or two types.

##### Stats
The stats of the Pokemon represent that Pokemon’s base strength in each of the different categories. There are six different stats:
 * HP - The Pokemon’s HitPoints. This determines how healthy the Pokemon is
 * Attack - The Pokemon’s physical attack power. This determines how powerful a pokemon’s physical attacks are.
 * Defense - The Pokemon’s physical defense. This determines how much damage the Pokemon will take from physical attacks.
 * Special Attack - This determines how powerful a pokemon’s special attacks will be.
 * Special Defense - This determines how much damage a pokemon will take from special attacks.
 * Speed - This determines the order Pokemon will take their turns in a battle. The Pokemon with a higher speed stat will go before one with a lower speed stat.

##### Egg Group
The Pokemon’s Egg Group determines who it can breed with. There are 15 Egg Groups: Monster, Water 1, Water 2, Water 3, Bug, Flying, Field, Fairy, Grass, Human-Like, Mineral, Amorphous, Ditto, Dragon, and Undiscovered. A Pokemon can only breed with another Pokemon of the same group, or with any Pokemon in the Ditto group. A Pokemon can be apart of any number of Egg Groups.

##### Evolution Information
This is information on a Pokemon’s evolution chain. When a Pokemon evolves, it changes into a new Pokemon, often with higher stats. That Pokemon can then evolve into another Pokemon, and so on and so forth. It is also possible for a Pokemon to evolve into different Pokemon depending on different conditions. A Pokemon can evolve by Level Up, by using a special item, or by trading.

##### Moves
A Pokemon can learn many moves if certain conditions are met. Moves are learned either by level up, by using a Technical or Hidden Machine, by visiting the Move Tutor, or through breeding.

##### Locations
This is a list of locations, or routes, that a Pokemon can be found in. Pokemon can be found in several different routes, or none at all. If they can’t be found in any route, it must be obtained in some special way.

---

#### Moves
The moves have power, elemental type, accuracy, PP(power points),and attack type. 

---

#### Locations
The locations have routes, region, and generations.  

## Other
http://docs.pokemonproject.apiary.io/#  
http://yuml.me/diagram/scruffy/class/draw
[Moves|Element Type; Attack Type; Accuracy; PP; Power]
[Pokemon|type;stats;egg group;evolution chain]<>-1..4>[Moves]
[Location|Routes;Region;Generations]<>-1..*>[Pokemon]
[Location]<>-0..*>[Moves]

Location has a aggregation relationship with pokemon in that there can be many pokemon in a location. If the container (the location) is destroyed, the contained (the pokemon) are still independent of the location and will still exist. Location also has with multiplicity association with pokemon in that there can be one to many pokemon for one location. Pokemon have a simple one to four aggregation association with moves in that a pokemon can have up to four moves but the contained class (the moves) is independent and will not cease to exist if the container (the pokemon) is destroyed. A location can contain a move with a zero to many relationship in that a location can contain a TM or HM(Technical Machine/Hidden Machine) which are items that can teach a move to a pokemon.

Tests: unit tests of the models
--------------------------------------------------------------------------------------------------------------

