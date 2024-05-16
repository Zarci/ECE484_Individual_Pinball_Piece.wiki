# Individual Pinball Piece - Final Report
- Blake Rile

> Note: I designed, fabricated, and assembled the elements on the playfield while Chris Lallo was responsible for the game logic (code) and hit detection testing.

## Introduction

As previously mentioned in the proposal found [here](https://github.com/Zarci/ECE484_Individual_Pinball_Piece/wiki/Proposal), the goal of this project is to build a miniature-scale pinball machine, which was initially constructed out of cardboard, and add 'embedded systems' functionality to it that makes the game unique fun and playable.

### Our Game
The first step to our design—and any pinball machine—should be the theming because you can design the on-field systems around that concept. For our design, we decided to have the machine player simulate a soccer Free Kick, where the difficulty would change depending on the number of goals scored. Our specific team's game would be themed around the Celtic football club.

---

## On-Field Systems / Play Area

Our idea for the play area was to build a 'pop-up' reciprocating mechanism that would act as our goalie and defender. Below is a simple MS Paint mockup of what this should look like.

![flipup_graphic](https://github.com/Zarci/ECE484_Individual_Pinball_Piece/assets/26750211/6c0e9445-be05-4c46-8104-b0aefdbc5226)

Before I can begin describing how I designed those to work, I must start when I decided to move away from a cardboard play area and laser-cut a stronger one out of maple plywood. To do this, I had to design an SVG with the exact dimensions of the original cardboard play area. You can find this file [here](https://github.com/Zarci/ECE484_Individual_Pinball_Piece/blob/main/Design%20Files/pinball_playarea.dxf).

![image](https://github.com/Zarci/ECE484_Individual_Pinball_Piece/assets/26750211/0e1fc9c7-0ef4-4286-81b3-3e80c5c52f6a)

From here, I started planning where everything would be placed on the field. This would include the goalie, defenders, and goal. I considered the 
appropriate distances from the goal they should be placed so the difficulty was well balanced. I then laser-cut the board again, cutting out slots for our people to pop out of. Below is an image before we painted and installed everything, ensuring everything fit.

![laser-cut](https://github.com/Zarci/ECE484_Individual_Pinball_Piece/assets/26750211/a0854ee6-3f83-4862-9ad1-caaf72695972)

Alongside all of this, I was designing the belt/track system that would reciprocate the player gantry along a predetermined path. This system needed a case that could be attached to the underside of the playfield; I designed this in AutoCAD to be 3D printed. This system had a synchronous timing belt that wrapped around two timing pulleys, one attached to a stepper motor, so we could have precise control over the defender's movements.

Attached to the belt is a bracket that holds a servo. When rotated 90 degrees, the servo moves a flagpole-shaped piece of wood through the cutout slot and onto the play area.

 - painting/art
 - flippers
 - belt tension
 - 

## Videos
 

