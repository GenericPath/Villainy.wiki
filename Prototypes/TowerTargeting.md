**Tower targeting** - How will tower targeting work?

**Authors**: Spring Han & Max Edwards

**Time to complete**: 3 days

**Prototype Scene**: Tower Targeting & Targeting Scene

Made a basic prototype testing that towers could shoot at moving targets and change target after the enemy was killed.

This brought up new questions such as:
- Tracking units when they enter in range to allow for closest, first etc.
- leading shots? do we want to avoid hitting the wrong target?
- readjusting aim each shot instead of shooting at the same target until they were killed. 
- collider implementation vs searching and instant damage logic
- targeting already dead targets

We decided to
- use searching by tags and distance to find which unit is the correct unit to target
- have quick enough shots that leading is not an issue in majority of cases
- switch target before each shot, to facilitate expected behaviour
- searching with delayed damage logic
- increase the speed of projectile so a projectile isn't sent to an enemy that is about to die

A new targeting prototype was then built on new logic that would allow for us to easily change which enemy is being targeted (E.g. first target, closest, last) and adjusted the system so that it was possible for the targeting to readjust after each shot. 
