This project is unlike any other I have worked on: I am coding without planning!
It's fun, but it comes with its own set of challenges. There are so many rewrites and bugs getting introduced to this project, but by focusing on adding features before working out the bugs, there are interesting things being added as spur-of-the-moment ideas.

That being said, there are some things that really need to get cleaned up. First and foremost is the entire flow:

## Player gathering phase
???

## Game start phase


## Input acceptable (turn & moves) phase
1. New turn begins, and input is restricted to certain players (currently 1 player)
1. start countdown timer on backend
1. emit countdown timer to front
1. If timer reaches 0 end the turn
1. accept/reject input
   1.1. Check input for validity (front matches backend, but this needs a unified file)
   1.2. Attempt action/moves (check move requirements and collision information first) (attemptAdjacent, attemptLine)
   1.3. Reduce move count if action/move will be successful
   1.4. update player position via PLAYER class, and pass it into MAP class
   1.5. Handle event for that tile and possibly end the turn immediately
   1.6. Perform check for hidden items
   1.7. redraw map for that player
   1.8. redraw maps for all other players (to update player positions, new items on the floors), but only for visible squares
   1.9. if move count is 0, end the turn
1. emit the turn to all players

