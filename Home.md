* Engine
    * Gameplay Loop maintains the player's position in the game and blocks waiting for transitions to fire
    * Network Dispatch Loop accepts requests from the user grabs the global state lock and attempts to complete the requested transition. If the transition is permitted the changes are committed and the lock is released.

* Components Lib
    * Card Decks
    * Dice