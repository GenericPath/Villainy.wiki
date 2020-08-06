**AoE** - How will area of effect attacks work?

**Author**: Max Edwards & Spring Han

**Time to complete**: 1 day

Prototype scene: Tower Targeting.
Prototyped AoE by creating a circle collider at the point of contact so that several enemies could be hit at once, centred on the initial target. This prototype was made on top of the initial basic targeting system.

Prototype Scene: AoE Scene
A new AoE prototype was made using the improved targeting system just to make sure that we could still make AoE work.

From these prototypes we had to consider how the system found the nearby targets upon hitting the initial target area. This lead to two different methods: searching by tag in an area or creating a collider to search an area.

We decided on using searching an area as the existing code for targeting was doing this however the switch will be easy if we find we have performance loss later on because of it.
