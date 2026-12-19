# Weekly Progress Details

## Week 1: 08/25
> Mainly focused on UI development and reworking script drafts.
- Solidified structure of main gameplay screen, broken down into individual reusable elements for ease of coding. Provided a preliminary wireframe sketch.
- Narrowed down initial menu options: what will be adjustable through the settings? How far back will text logs display?
- Investigated various `GODOT` plugins and frameworks to streamline development. Investigated both `ESCORIA` and `POPOCHIU`, the latter of which will be used.

`POPOCHIU` is a `GODOT PLUGIN` that will enable easy implementation of **point'n'click** functionalities (mouse click input trigger and item acceptance of input trigger), as well as streamlined sprite and BGM/SFX management. Further `POPOCHIU` documentation can be found [here](https://carenalgas.github.io/popochiu/).

The game's story and script is being written in `SCRIVENER`. The script structure is currently split into scene-by-scene dialogue, listing out every clickable object and the dialogue resulting from the interaction. Inter-character dialogue is written in subsections (screenshots will be added later).

## Week 2: 09/01
> Created grey-box style wireframes for each of the three main gameplay screens' UI. Continued reworking script drafts.
### Wireframes:
![primary gameplay UI wireframe](https://github.com/mayafp99/CPS485-PROJECTS/blob/main/MAIN.png)

![in-dialogue gameplay UI wireframe](https://github.com/mayafp99/CPS485-PROJECTS/blob/main/MAIN_DIALOGUE.png)

![unattached dialogue gameplay UI](https://github.com/mayafp99/CPS485-PROJECTS/blob/main/MAIN_MONO.png)

## Week 3: 09/08
> Scripted and implemented demo of a reusable TextBox class to display main dialogue.
- Utilized in-scene nodes to full functionality.
- Utilized Tweening (text appearance animation) as an in-line, in-function instantiated variable due to Godot 4.0 and onwards deprecating Tween as a scene node option.
- Applied temporary theming through theme overrides and uploaded custom font.
### Script:
![TextBox script](https://github.com/mayafp99/CPS485-PROJECTS/blob/main/TextBoxScript.png)

### Demo:
![TextBox demo](https://github.com/mayafp99/CPS485-PROJECTS/blob/main/TextBoxDemo.png)
## Week 4: 09/15
> Created and implemented full UI assets.
- Utilized Godot's TextureButton to instantiate changes on hover and click as opposed to the default Button node.
- Set all texture rendering to Nearest in order to preserve bitmap fonts and other sharp edges from .png format assets.


https://github.com/user-attachments/assets/3106d790-b78f-419a-8b7a-1cf3512ab9b2


## Week 5: 09/22
#### Intro scene fully implemented and playable!
- JSON-based dialogue system built ground-up.
- Visuals consisting of personal photography and royalty-free/public domain bashed in Photopea and filtered in Dithermark.

> **Current bug:** dialogue tween does not display full block upon unhandled input, skipping straight to the next instead.
> **Possible fixes:** redefine tween scope, instantiate multiple tweens to handle start/stop and visible ratio signals, or re-implement animation with a timer or animationplayer node.

Also considering changing main text display node type from Label to RichTextLabel to enable text effects and other customization.

<sub> Screen recording is too large of a file for GitHub...</sub>

## Week 6: 09/29
> Bug fixes and visual development.
- Tween bug was fixed, and input detection was globalized as a left-mouse-button click detector, allowing for the entire game to be played solely through the mouse.
- Continued finding public domain images to use, photobashing, filtering, and implementing in the game without functionalities so as to get a feel for the look.
<img width="949" height="492" alt="Screenshot 2026-10-07 164104" src="https://github.com/user-attachments/assets/f7c7559a-624b-490d-9945-fa0619e6b692" />

## Week 7: 10/06
> Interaction system development and music.
- The initial idea for the interaction system was Sprite2D based with Area2D and CollisionPolygon2D child nodes to make each element of the scene its own independent clickable object.
- Godot's Area2D posed a massive issue with prioritization. Area2D's standard size caused nearby sprites to overlap, parsing a click on one through both, but only displaying one of the called dialogues. Any suggested fix for this required some sort of stack-style implementation (storing all sprites in an array and marking off those that have been interacted with, etc), which was a problem as there isn't an inherent order in the game--it's the player's choice!
- The goal with this implementation was to globalize and de-clutter code as much as possible, but in trying to find something, the code just kept getting messier. So, the solution seemed to be implementing the clickable areas as ``buttons`` and using their built-in signal.

- This week also marked the beginning of custom soundtracking for the game, as my friend very kindly volunteered to help create it.
<img width="1002" height="565" alt="Screenshot 2026-10-07 164053" src="https://github.com/user-attachments/assets/18db1ff4-90cb-4d9c-a625-5b379a769634" />

   
## Week 8: 10/13
### Mid-autumn break
Predominantly worked on concept art and sprite sketches.
<img width="1711" height="871" alt="image" src="https://github.com/user-attachments/assets/a2afc44a-f6af-49e9-8fb9-48fe381fa7ae" />

## Week 9: 10/20
> Setup for major gameplay implementation.
- Converted all narrative and dialogue for the first chapter from the .scriv file to the necessary JSON formatting. Finished creating all background assets (photobashing backgrounds and setting the dithering filter).
Also started the main menu, and drew some concept art/CGs.
- Created and arranged all the buttons on the scenes, making sure the click target area was clipped to their shape.
<img width="1218" height="634" alt="image" src="https://github.com/user-attachments/assets/d4f8dfd0-0f96-4f83-b584-255fc982ac5c" />
<img width="1198" height="648" alt="image" src="https://github.com/user-attachments/assets/f7182bb5-1039-481d-8bb2-6c48a319c956" />
<img width="1200" height="800" alt="image" src="https://github.com/user-attachments/assets/a0e50aa3-f99b-4734-ba4b-7141bff0fdb7" />



## Week 10: 10/27
> First major implementations.
- Linked all JSON file contents to the embedded dialogue system (intro scenes and monologues).
- Scripted all scene changes for linear dialogue display (intro scenes and monologues).
<img width="1190" height="666" alt="image" src="https://github.com/user-attachments/assets/caf84f02-7f24-4ec5-a98c-45805815c45f" />
<img width="305" height="679" alt="image" src="https://github.com/user-attachments/assets/2c4af294-15b5-42be-9c86-7ca3bb48922a" />

## Week 11: 11/03
> Secondary UI implementation.
- Implemented player decision-making system using the same JSON file format in combination with Godot's ButtonMenu resource to allow for branching dialogue and scenes.
- Brought in a secondary UI for phone-messaging dialogue and decision-making. This proved a bit difficult, as additional custom signals had to be created to trigger the switch between UIs at the correct time. This also affected the choice-making in the secondary UI; the buttons showed up too early as both UIs, even when one was hidden, were processing their JSON files at the same time.
<img width="1190" height="667" alt="image" src="https://github.com/user-attachments/assets/03d43b92-e42b-4e89-9a9f-51568f9d544e" />

## Week 12: 11/10
> Scene transitions.
- Implemented an autoload-based system for automated scene transitions using Godot's READY/PROCESSING/FINISHED states.
- Created a simple loading screen, simply fading black in and out using the AnimationPlayer on a UI node.
- Had to figure out the correct way to call the scene transition/loading screen. As some scenes in the game have linear dialogue and some have buttons to be pressed, it was difficult to just put the signal call towards the same node it would come from; this would work on the former case, not the latter. So, I spent some time coming up with a solution:
  1. For every single scene, upon instantiation, the built-in .getChild() method would run through and index a counter for each child node of type TextureButton present (these are each scene's clickable elements).
  2. A new custom function would be placed in the main script; for every node of type TextureButton pressed by the player, it would be added to an array.
  3. Each time an item was added to the array, it was compared to the index.
  4. When the number of items clicked was equal to the index, the transition autoload waits for the JSON file to process an "end" key with a blank display value.
  5. The "end" key calls the autoload signal, which pulls up the next scene.
  6. In the case of scenes containing only linear dialogue, the index remains at 0, and the "end" key still just calls the next scene once the dialogue is over.
It's a tad contrived and I'll do my best to optimize it as I continue to work on the game, but it's entirely my own, so I'm proud of making it work nonetheless!!!

## Week 13: 11/17
> Sprites, main menu, and options.
- Finished putting in all JSON dialogue and button functions.
- Added sprites and portraits during dialogue.
- Finished the main menu and linked it to the opening scene.
- Started a basic settings/options menu, but it kept freezing up Godot and crashing my laptop whenever I tried to test larger-scale changes (font size changes, save files, the like). Hopefully once I clean out my computer and update Godot I have some more luck.
<img width="1187" height="673" alt="image" src="https://github.com/user-attachments/assets/5ef3edd1-c365-48db-9ee3-52bf365cd1e4" />

## Week 14: 11/24
> Final Tweaks
- Ironed out a temporary fix for buggy choice-making mechanics when switching between UIs, made sure all file paths were in-place for reading and displaying dialogue, and put in all background music.
> First version of trailer made!
- Mostly through fooling around on CapCut with an abstract idea and an atmosphere in mind.
- Aimed to supplement the tri-fold board and expose those less familiar with the genre to the nature of visual novels.
- Briefly showcases the technical systems created in action without delving too deeply into the code.
  
## Week 15: 12/01
Final preparations for showcasing! Finalized basic system diagrams and made the tri-fold board. Woohoo!!!
