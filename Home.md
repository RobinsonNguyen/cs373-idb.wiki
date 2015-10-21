Welcome to the PokeMasters Wiki!

**Title:**
==============================================================================
**Group Name:** Pokemasters  

**Group Members:** 
 * Tucker Long
 * Robinson Nguyen
 * Joao Marcos Eloy
 * David Toth
 * Brett Kercher

**Introduction:**
==============================================================================
Our domain is pokemasters.me. We wanted to make a better information look up for pokemon games by making existing websites easier to read and more user friendly.

Users would come to our website in order to learn more about attributes of Pokemon, their locations, and the locations of in-game items and trainers.

######Finding Pokemon 
***
One of the main objectives of the Pokemon series is to catch all of the Pokemon in order to fill in the encyclopedia the player has called the Pokedex. Once a player finds a Pokemon, he must then capture it so data about that Pokemon can be automatically captured in their Pokedex. Our website will have a Pokedex page for every single Pokemon in the game, and will contain the locations that that Pokemon can be found in for each of the Pokemon games. Users would come to our website in order to see on which Route or Location they can find a Pokemon, and the method that that Pokemon is found in a route. When a player first enters a route, they have no in-game information about where that Pokemon can be found. In the game, walking in a certain area will yield a percentage chance to find a Pokemon. Some Pokemon are very rare while others are very common, so in order to save time and help trainers complete their Pokedex, they will visit our site in order to find out which Pokemon can be caught in which Locations. Our Location page will list every Pokemon that can be found in that Location so that players can be confident they are not wasting their time by continuously finding Wild Pokemon in order to see if the Location actually contains a rare Pokemon they simply have not encountered yet. So, whether looking for a specific Pokemon to complete their Pokedex or looking to make sure they have caught all available Pokemon in a route before continuing with their journey, users will be able to quickly and conveniently find the information they are looking for on our site.

Walkthrough
######Beating Routes  
***  
In the Pokemon series, players will generally walk through Locations in order to get past them to challenge 8 Gyms, where they have to defeat the leader in a Pokemon battle in order to progress their adventure. On our website, users can go to the location they are currently on and find a list of the trainers that will challenge them on the route as well as the Pokemon Team that those trainers will use. Our site will list the level and the Pokemon that those trainers will use, so in order to prepare for battle, users can select Pokemon that will have a particularly strong advantage against those teams so as to increase their chance of success in making it through the route. In Pokemon, there exists a battle mechanic called "type advantage". For example, Water-Pokemon are strong against Fire-Pokemon since water puts out fire. Because our site will list the Pokemon that each trainer and gym leader will have, players can choose to use Pokemon with a "type advantage" against those opponents, allowing them to claim victory more easily. Users can come to our website as a walkthrough in order to help them get past these locations.  

######Items
***
In the Pokemon franchise, players are required to seek out some items that they need in order to advance through the storyline of the game. Almost all the time, these items are located in cities or routes. Our Location page will display all the items that can be found on a route, so that players can look to see where they need to go in order to obtain a certain item in order to save time or if they were having difficulty finding it in the first place. Also, there are moves that can only be taught to Pokemon if the player first finds their location in the game. These moves are called HMs (hidden machines) or TMs (technical machines), which are frequently placed in hidden locations on routes and in cities that the player first needs to thoroughly explore before they can find. Depending on the move, TMs are essential to Raising Pokemon, and HMs are necessary in order to proceed through the game. Whether the item is a necessary key-item they need to progress through the game, a one-time-use item that can make their journey easier, or a TM or HM, users will come to our site in order to obtain that information.

######Raising Pokemon
***
Another objective in the Pokemon franchise is to raise a strong Pokemon team so as to battle other players and win. Raising Pokemon plays a very heavy role in whether or not a player can become victorious during a Pokemon battle. The players need to make sure their Pokemon learns the right moves as they level up, and that their team, overall, has a good breadth of move-types (such as water or fire) in order to have the greatest chance of being able to strike an enemy Pokemon with a move-type it is disadvantageous to. This will result in a "super-effective" hit, which will score twice the damage as a regularly effective one.

######Moves
***
Our website will list all of the moves a Pokemon is capable of learning and the means through which they can learn those moves. Users will come to our website before putting in the long effort of raising a Pokemon Team so that they can decide on which Pokemon is right for their team. Being able to tell which Pokemon can learn which move is essential to doing that. By visiting our page, players can see the level at which Pokemon may naturally learn moves, or whether an in-game item must be used in order to teach that Pokemon a certain move. In the case where they must use the in-game item, our site will tell them where those items can be found, which will link to one of our Location pages. After knowing which Pokemon can learn which moves, users can plan their ideal team and proceed to raise that team. Users will visit our site in preparation for that.

######EV
***
While raising Pokemon, there is an in-game mechanic called "EV", or, "Effort Value" that influence the basic stats that a Pokemon has as it levels up. For example, if a user wanted to raise a Pokemon to have a high DEF (Defense) stat, they would need to search for a Pokemon that yields a high amount of DEF points when defeated. Users will visit our website in order to see what EV points each Pokemon yields when defeated, which will be listed in our Pokemon Pokedex page we have for each Pokemon. In the Pokemon franchise, usually, evolved-Pokemon yield more EV points than non evolved-Pokemon. Since Pokemon require a high level to evolve, most evolved-Pokemon are not very common in the wild. Enemy Trainers that a player encounters during their adventure, however, usually have Pokemon that are at a substantially higher level than that of the Pokemon found in the surrounding wilderness. If a user was searching for an evolved-Pokemon in order to defeat, they would be inclined to see which Pokemon an enemy trainer has. Our website will have, on our Pokemon Pokedex page, locations and trainers that have that Pokemon, as well as the location of those trainers. So, users will visit our site in order to find the location of Pokemon that yield the right category of EV points they are looking for as well as the Pokemon that can yield the most of those points, thus reducing the amount of time they have to spend searching and fighting the right Pokemon in order to raise their own Pokemon with the stats they desire.

######Evolution Chains
***
Evolution, one of the fundamental concepts of the Pokemon franchise, is when a Pokemon meets a certain condition, they transform into a more powerful version of themselves, with greater stats than they had before. There are many different ways to evolve a Pokemon. most evolve through leveling them up to a specific level, but some Pokemon need to have an item applied to them or need to level up in a certain in-game location in order to evolve. Our Pokemon pokedex page will list the Evolution Chain (which Pokemon evolves into which) for that Pokemon as well as the method required to evolve that Pokemon. Users will come to our site in order to look up the Pokemon they have and see if their Pokemon will naturally evolve through time by leveling up, or if some other means they did not know about previously is required to evolve their Pokemon.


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

