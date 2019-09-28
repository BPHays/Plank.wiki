# Project Components

* Engine
    * Gameplay Loop maintains the player's position in the game and blocks waiting for transitions to fire
    * Network Dispatch Loop accepts requests from the user grabs the global state lock and attempts to complete the requested transition. If the transition is permitted the changes are committed and the lock is released.

* Components Lib
    * Card Decks
    * Dice

* Client???

# Simple POC Games

## Liars Dice
##### Description
All players begin with a dice cup containing N Dice. The dice are rolled. The global state of the game contains a number of dice and a value on the die. The initial values should be 0 and 0. Each player must choose to call or to make a new wager. Each wager consists of two values. One is the value on the die and the other is the number of dice showing that value. For instance 3 5's or 4 4's. When wagering the player must increase either the value on the dice or the number of dice from the value's put forward by the previous player. When calling all dice are shown and if the previous player was "lying" meaning that there was there not X Y's across all players cups, the player calling loses a die, however if there are X Y's then the player who called loses a die. At this point the dice are rerolled and gameplay continues. Once a player has no dice to wager they are removed from play. The final player standing is the winner.

#### Implementation
```
               /--------------------\
               v                    |
(start) -> <selector> ---> (call)---^
               |       \-> (wager)--^
               |              ^     |
               |              .     |
               \---------> (wait)---/
```

*Call Transition Format*

A singleton message

*Wager Transition Format*

N Dice x Value

*Wait*

This is an implicit transition, which depends on either the call or wager actions, by the active player
