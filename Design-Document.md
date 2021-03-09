> *Note: This is the design document I included in my submission to the Google Form; it is essentially the presentation I made for the club in essay form. I decided to port it here in case we need it for future reference.*

# Introduction

Picture this: You go into the arcade, come across an intriguing shoot-em-up cabinet, and pop in a coin. The game is fun and all, but isn’t it so frustrating that all the enemies have these fancy, elaborate patterns when all you’re stuck with is a measly peashooter? Especially the bosses: just how are they able to swamp the entire battlefield with bullets?

![](https://i.imgur.com/9J4Zp3U.png)

_They’re so unfair!_

And then, despite the disparity, you pull through. You shower that boss in your peas and watch it go down. You see your character change shape, looking a little more like the foe you destroyed. Curious, you push the fire button, and… Woah.

![](https://i.imgur.com/7FQGrAD.png)

_You’re so unfair._

# Game Synopsis

_Pathogen (name subject to change)_ is a side-scrolling, bullet hell arcade shooter in which the player has the ability to copy opponents’ bullet patterns. The type of enemies copied can differ between playthroughs, which introduces a roguelike element into the game. The objective of the game is to clear all stages without getting a game over. Comparable games that served as inspiration for this project include _Touhou Project_ (particularly the 18th entry announced last week _[note: 27 February]_), _Gradius_, _Mega Man_, _Star Fox_, and the roguelike genre in general, with _Pikmin 2_ and _Risk of Rain_ immediately coming to mind as examples. 

# Theme

To tie in with this semester's theme of "containment," _Pathogen (name subject to change)_ takes place in a human body, similar in concept to the film _Osmosis Jones_ and the manga _Cells at Work_. The player takes control of an experimental medicinal injection administered to a young, terminally-ill patient in a last ditch effort to save her life. What makes this vaccination unique is its ability to copy the DNA of pathogens it destroys, and use their attributes against them; this is manifested in the game's bullet copying mechanic. 

# How We’ll Make It

The skills and resources necessary to create _Pathogen (name subject to change)_ are not set in stone and rather flexible. The game only makes use of two dimensions, so an engine with 2D capabilities is required. Seeing as most club members are likely familiar with the Unity engine, we will most likely go with that; if another engine may be a better fit, or if others are more comfortable with something else, we may go with that instead. Other ideas I had are Unreal, Godot, and Game Maker Studio, which I believe all have some sort of 2D capability.

Work contributions are planned to be handled through a Git hosting service, most likely either GitHub or GitLab. Ironically, I am more familiar with Git than Unity (although I still consider myself a novice), so I am comfortable instructing those new to it.

Seeing as I have very little experience with game development, I do not have stringent expectations for team members: everyone interesting in helping, in any way they can, is welcome. This will be a learning experience for all of us.

# Project Goals

Before doing anything, it is vital to define what exactly we seek to accomplish. Given that we are all students, some even with jobs, we will only be able to focus on this during our rather limited free time, so I would like to set the scope rather small. As such, I think we should focus on creating a minimum viable product (MVP), with these as our specific goals:

    • The bare necessities of a shoot-em-up
    • Copy system
    • One stage of a randomly generated set of enemies

Although I envisioned _Pathogen (name subject to change)_ as a full length arcade game with six stages, that would require much more man-hours than what will be available to us, so I believe one randomly generated stage (similar in execution to _Pikmin 2_) manifests the concept's spirit whilst being easier to manage. Similarly, bullet hell games are intricate and require a lot more thought and fine-tuning to be fair and balanced; I think bullet density on par with _Gradius_ will be much easier to manage. The copy system is the defining mechanic of the game, so although it may be complex, it is still necessary to include; however, even a simple implementation will be sufficient.

# Stretch Goals

While not a priority, I had several complex ideas that I would have ideally liked to see fully realised while conceptualising this game. These can be considered “stretch goals” of sorts and are not strictly planned; we will get to these if we are able to.

As stated prior, my original concept for the game’s progression involves six levels akin to most other shooters, but with branching, overlapping paths. To those familiar with _Star Fox 64_, I would compare it to that game’s stage structure. Depending on how players perform in each stage or what sorts of abilities they acquire, stages can dynamically change in appearance, obstacles, and order.

I have ideas for a narrative and world I would like to explore with this project. Like Osmosis Jones and Cells at Work, each character would be represented as a cartoon personification of cells and microorganisms found in the human body. Each stage would be a different part of the body, represented as a landmark: two ideas I had are a thunderstorm for the brain, with the clouds showing the patient's memories, and the veins being a highway. The storyline is a tragedy about disease and a criticism of the for-profit corruption of the healthcare and university industries, as well as the popular misconception of science as an infallible belief system as opposed to a dynamic, ongoing process of discovery.