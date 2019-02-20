# User Story 1: Captains' Quarters

### Card:
As a player, I want new ways to kill ships so that strategy is more important.

### Conversation:
Speaking with the customer, they enjoy the feeling of out-thinking their opponent. Currently they are dissatisfied with the lack of diversity in how many ways there are to kill ships. The customer expressed boredom at the repetition of finding a ship and filling it with hits. They had an idea of being able to shoot multiple squares at the same time, however i raised the concern of breaking the balance of the number of shots fired by each player. We then collaborated to land on the idea of sweet spots on the larger ships. These spots will sink the ship if it is hit twice. It successfully adds more strategy to the game by deciding to continue hitting the sweet spot or to finish out the ship, while also shortening the length of time to sink the larger ships.

To summarize:

-Add sweet spots to the larger ships.

-Sweet spots require 2 hits to sink the whole ship.

-Only add to the Battleship and Destroyer, for it adds no real strategy to add to the Minesweeper which was the goal.

### Confirmation:
This function has three main areas that need testing:

-Does the captains' quarters actually sinks the ship if hit twice?

-Does the game board clearly display the captains' quarters after it has been hit the first time as being distinct from a normal hit?

-Does the board display the entire ship once it has been sunk by hitting the captains' quarters twice?

# User Story 2: Sonar Pulse

### Card:
As a player, I would like to speed up finding ships, so that i don't spend most of my time playing your game missing.

### Conversation:
Speaking with the customer, they are unhappy with the length of time it takes to find subsequent ships. They complain that it takes too long to find ships, especially if they get unlucky in their guesses. They were expressing interest in some sort of sonar system that would scan the whole board and give them a ping in the location of the opponent ships. After explaining to them that that may end the game too quickly and discussing thematic alternatives we settled on a sonar pulse that the user can place on the board after sinking their first ship. This pulse will reveal squares on the board that are occupied by ships in a 3 square radius from where the user places the pulse. The customer was still dissatisfied with how little was revealed and so we decided that the user should have access to 2 of these pulses after sinking the first ship.

To summarize:

-Add the sonar pulse action to the game.

-User gets 2 charges after sinking their opponents first ship.

-Reveals a 3 square radius of the game board, showing the location of ships. The pulse does not count as a hit on the ships and does not reveal the Captains' Quarters on the Battleship or the Destroyer.

### Confirmation:
This feature has 3 main areas that need testing:

-Does the user successfully get 2 charges of the sonar pulse after sinking the first ship?

-Does the sonar pulse reveal the correctly sized area on the game board?

-Does the revealed area correctly display if there are ships present without disclosing the location of the captain's quarters?