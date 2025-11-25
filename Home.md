# Memories - The horror of forgetting

Converse with strangers who expects you to know them. Who are these people and where should you know them from? Recall shared experiences from your memory, before upsetting your interlocutors too much with your forgetfulness.

Gradually, you remember that you wanted to present your newest invention at the annual space symposium this week. An important opportunity to find partners for the development of the first prototype of your new propulsion system for space-cycles! Can you sort out your memories before the conference ends and the potential business partners disperse back to their works?

The player takes the role of an independent researcher attending a conference where they wish to find a partner to develop a first prototype of their newest invention. But His memories are failing him. Where does he know this person from? Was it one of his former students? Or a colleague?

## Game Design
This game seeks to combine the mechanics of a choice based text adventure, and the popular card game about revealing matching pairs known as "Memory" or "Concentration". The game presents scenes and NPCs from a first person perspective.

### Memory game
Very well known card game.
Player vs NPC.
In a digital version, the cards can be shuffled when a player first reveals them. This allows the game to control amount of luck experienced by the player. This control can be used to create a mood..

Additional mechanics:
- Shuffle certain cards anew. NPC (or possibly Player) can reshuffle some some previously revealed cards. For example an entire row of cards can be shuffle again.

### Choice based text game
Narrative dialog game where player is in the situation where they are talking to people they once new, but forgot.

## Graphics
Three layers:
- Two point perspective projection (no vertical distortion). Used to render NPC, memory cards and environment.
- Full 3D Pointclouds rendered over the previous layer.
- 2D layer to render dialog text and UI.