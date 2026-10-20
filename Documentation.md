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
## Week 9: 10/20

## Week 10: 10/27

## Week 11: 11/03

## Week 12: 11/10

## Week 13: 11/17

## Week 14: 11/24

## Week 15: 12/01
