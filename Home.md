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

Design: 
--------------------------------------------------------------------------------------------------------------
RESTful API  
DB models  
We current have three models, Pokemon, moves, and location. Pokemon comprises of attributes describing the type, stats, egg group, and evolution chain. The moves have power, elemental type, accuracy, PP(power points),and attack type. The locations have routes, region, and generations.  
http://docs.pokemonproject.apiary.io/#  
http://yuml.me/diagram/scruffy/class/draw
[Moves|Element Type; Attack Type; Accuracy; PP; Power]
[Pokemon|type;stats;egg group;evolution chain]<>-1..4>[Moves]
[Location|Routes;Region;Generations]<>-1..*>[Pokemon]
[Location]<>-0..*>[Moves]

Location has a aggregation relationship with pokemon in that there can be many pokemon in a location. If the container (the location) is destroyed, the contained (the pokemon) are still independent of the location and will still exist. Location also has with multiplicity association with pokemon in that there can be one to many pokemon for one location. Pokemon have a simple one to four aggregation association with moves in that a pokemon can have up to four moves but the contained class (the moves) is independent and will not cease to exist if the container (the pokemon) is destroyed. A location can contain a move with a zero to many relationship in that a location can contain a TM or HM(Technical Machine/Hidden Machine) which are items that can teach a move to a pokemon.

Tests: unit tests of the models
--------------------------------------------------------------------------------------------------------------

