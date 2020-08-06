**Unit pathing** - What system (A* vs custom) and how does the system function?

**Author**: Spring Han

**Prototype scene**: Targeting scene

We wanted a system that simply lead the units from one point to another without them getting lost or stuck or anything of the sort. 

We used a simple node base pathing system as it is simple for the AI to follow and to create as well as all we need for the current game. It also removes the need for any collision detection or creating colliders for the entire map and terrain.  We also stuck to only having a single lane for the units to travel through since having more would make the designing of maps much more difficult. The system works well and took about an hour/two to make.
