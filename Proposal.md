# ECE484 Final Individual Project Proposal

### Blake Rile

# Introduction

Our group will be developing a cardboard version of a pinball machine. The theme of our project will be a recreation of a "Free Kick" with the player playing as a Celtic player. There will be many different embedded systems that will work together with the game logic. Still, for my piece I will be implementing an LED strip effect system, scoring system on a LCD module, and implementing the theme.

# LED Strip

The LED strip will be placed along the sides of the playfield and will have multiple uses while the game is being played.
  - At all times when an "Game Event" isn't currently taking place, every other light will be alternating the Celtic's colors (Green/white)
  - [Game Event]: When a goal is scored, the lights will display a "celebration" effect 
  - When the ball is shot out of the launcher, a led follow effect will take place, simulating it's launch
  - [Game Event]: Referee is hit - RED Card - Lights go red for some delay
  - [Game Event]: Defenders are hit
  - [Game Event]: Goalie is hit
  - & more to add in development

# LCD

The LCD will display the player's score, which will be affected by the following:
  - Hit any object(player) on the field: score is subtracted & amount is dependent on state of game
  - Score a goal

# Theme
  - The play area will be painted green (like grass) and a goalie box & penalty box will be denoted with white paint marker lines
  - the flippers will be redesigned as "cleats" and 3D printed for strength
    