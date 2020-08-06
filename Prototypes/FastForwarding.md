**Fast forwarding** - What speed should fast forward be?

**Author**: Damian Soo

**Time to complete**: One day

**Prototype scene**: PlayPause


We wanted to know the ideal speed we should give to the in-game fast-forward button, as without rounds could last a lot longer than we want and could leave the player bored waiting for units to pass. This was also used as a test to see how to implement fast-forwarding in the game.

We created some basic controls to do with time control (play, pause, fast-forward), we tested out differing speeds for the fast-forward, initially the fast-forward speed was only going to be 2x, but this was still quite slow so we changed to be 4x, but this may still be too slow (or fast) depending on how lengths of some levels become. Time is changed changing the  Time.timeScale variable as this will change the speed of all objects.

A question that we arrived at is do we want to allow the player to still be able to interact with the game in the paused state (selecting and casting spells, summoning units).
