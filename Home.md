All the journal response see right under Jerry's Journal
All the demo links are shown under each week.

# WEEK 5/6/7: MIDTERM PROJECT
- NO CLASS NEXT WEEK, Robert is away at GDC

### DEVELOP
- prototype your midterm project, upload a webplayer by TUESDAY 3/3
- don't forget to link to your project's github repository

### JOURNAL
- post a 2 sentence pitch (see below for format) + 1 paragraph description of the player's critical path
- post an image (take a photo with your phone, etc.) of your PAPER SKETCH

### MIDTERM PROJECT PROTOTYPING
make a small 3D game where we explore a world and then leave it
- it must have a functioning player object with collision (see GitHub repo, week 5)
- it should last 5-10 minutes
- it must have an ending
- there should be at least one puzzle / challenge / activity
- you may NOT use any outside assets (any that you don't make, or any that aren't already included with Unity) until March 10th.

1) WRITE A PITCH. The pitch should have two parts:
a) CONCEPTUAL - "Explore a deep cave system and reach the surface."
b) MECHANICAL - "A bunch of jumping puzzles, play with a torch."

2) PROTOTYPE INPUT AND CORE PREFABS
a) have a "test laboratory" that demos everything in game, working
b) test your game!!! export to web player once!

3) PROTOTYPE THE WORLD
a) sketch the world on paper, explain the critical path to someone
b) begin blocking-out the world in Unity
c) test your game!!! export to web player once!

Demo: [Midterm explosion] (https://dl.dropboxusercontent.com/u/12912630/gamedevelopmentnyu/HW5/Builds.html) | [GitHub] (https://github.com/xxks-kkk/GameDevelopmentNYU/tree/master/HW5)

# WEEK 4
### JOURNAL: read 10PRINT ch. 25 REM PORTS TO OTHER PLATFORMS
- what qualities make for a "good" port in game development?
- describe one change the authors made to port 10PRINT to a different platform, and why they did that
- what is an esoteric programming language? why do they exist?

### DESIGN: make a Rube Goldberg machine
- as before, you must upload your Goldberg project folder to GitHub
- 7 phases / stages
- camera: can be static or dynamic (parent it to a physics object? a ball? a box on a ramp? a falling box?)
- include at least 2 physics objects you made from Maya... remember the limitations with mesh colliders
- include school-appropriate music (no music by OK GO or you get an F)
- add at least 1 Particle System http://unity3d.com/learn/tutorials/modules/beginner/live-training-archive/particle-systems

Demo: [Rube Goldberg](https://dl.dropboxusercontent.com/u/12912630/gamedevelopmentnyu/HW4/Builds.html)

# WEEK 3
### Maya notes:
* BEFORE DOING ANYTHING ELSE, turn on "Backface Culling" (in the Maya camera pane's menu bar under "Shading")
* BEFORE GOING BACK INTO UNITY FROM MAYA, "Edit > Delete by Type > History" and "Modify > Freeze Transforms"

### JOURNAL: 
- read 10PRINT ch. 15
- the text argues that a Commodore 64 emulator has certain limitations vs. an actual Commodore 64 machine... what are those limitations? are they based in hardware or software?
- is the 10PRINT variant in figure 15.5 a better or a worse version of 10PRINT? why?
- what is the point of the "random sound" section at the end of the chapter? 

### DEVELOP: "treasure hunt"
* make a SIMPLE top-down "2.5D" game where we control a spaceship exploring a landscape... for your spaceship controller, finish the code we started in-class: https://github.com/radiatoryang/nyu_studio_spring2015/blob/master/week03/Assets/Richard.cs
* give us clues as to where the treasure is; display these clues as UI Text elements on the screen
* based on distance (use something like "if ( Vector3.Distance(x,y) < z )..."), change the text hint on the screen... for more info, see http://docs.unity3d.com/ScriptReference/Vector3.Distance.html
* when we are close enough to the treasure, let us press SPACEBAR to activate the treasure and win the game
* in Unity, use the Terrain Tool with custom textures from cgtextures.com; you should probably download "Tiled" textures, and import them by putting the .JPG somewhere in your Assets folder
* in Maya, make at least 4 models: a UFO player model, a treasure, 2 landmarks (e.g. a mountain? statue?)
* in SourceTree, commit and push the completed project folder to GitHub, and LINK TO THE GITHUB REPO PAGE!!!

Demo: [Treasure Hunt](https://dl.dropboxusercontent.com/u/12912630/gamedevelopmentnyu/HW3/Builds.html)

# WEEK 2
### HOMEWORK: "text adventure"
* complete the code worksheets; if you are a code wizard, that's great -- these worksheets should be really easy for you then! you can do these with a partner, but if you do, make sure you understand all the answers and don't just fill them in without thinking, or else you're just wasting your tuition and my time
* complete the text adventure lab; add additional rooms, reskin the world with your own locations and room descriptions, and add at least one more gate

### JOURNAL: read 10PRINT ch. 10 "Introduction" (PDF available at 10print.org) and answer the following:
* what is the function of the "10" in the 10PRINT code, why is it there? why do we NOT use similar practices today?
* summarize briefly how the 10PRINT line of code works, in 1-2 sentences. why is the random function doing? why is the number 205.5 in there?
* what is the difference between software studies and platform studies? is this relevant to game development? why or why not?

Demo: [Text Adventure](https://dl.dropboxusercontent.com/u/12912630/gamedevelopmentnyu/HW2/Builds.html)

# WEEK 1
### HOMEWORK: "poetic landscape"
* a school-appropriate "poem" made of UI Text object(s) in a custom font from dafont.com (http://docs.unity3d.com/Manual/class-Font.html / http://docs.unity3d.com/Manual/script-Text.html)
* accompanying school-appropriate music (http://docs.unity3d.com/Manual/class-AudioSource.html)
* a Unity terrain with 3+ different texture types (http://docs.unity3d.com/Manual/script-Terrain.html) and 1+ grass and 1+ trees
* add a skybox and fog (http://docs.unity3d.com/Manual/class-RenderSettings.html / http://unity3d.com/learn/tutorials/modules/beginner/graphics/using-skyboxes)
* use the default STATIC NON-INTERACTIVE CAMERA!... **DO NOT use any Unity sample character or vehicle controllers or I will give you an F for this assignment**
* post a link to a working Unity web player, hosted on a web server, use Itch.io or Gamejolt if you don't have a server
* if you need extra help, first watch Beginner video lessons 1-7 and 10 here: http://unity3d.com/learn/tutorials/modules/beginner/editor

### JOURNAL PROMPT:
* First, read Liz England's "The Door Problem" -- http://www.lizengland.com/blog/2014/04/the-door-problem/ -- are there any dev roles listed there that surprised you? Which sounds the best, and which sounds the worst to you? etc.
* Define "game development"! what does it involve doing? What disciplines or skills do you need to practice to be a game developer? Is it easy or hard, and why? How is game development different from game design? (address all of these questions in one lucid (150+ word) journal entry ON YOUR PERSONAL WIKI PAGE!... )

Demo: [LandScape](https://dl.dropboxusercontent.com/u/12912630/gamedevelopmentnyu/hw1/version2/Builds.html )