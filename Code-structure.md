A short indroduction to my code structure and class arrangement.

- TDG_Game
  - TDG_EventHandler
  - TDG_GUI
  - TDG_GameBoard
    - TDG_View
    - TDG_Background


# Class info: 
TDG_EventHandler:
- Like the name implies it catchs all user interaction with the keyboard.
   - Get player movement commands.
   - Get window commands, like close game (esc). 

TDG_GUI:
- Contains important information about the window and renderer.
- Nessesary to be able to render something on the screen.

TDG_GameBoard:
 - Its left upper corner has the position of (0,0).
 - Every entity or the field of view depends on its position.
 - All used position shall be greater than zero (x and y coordinate).
 - Render background and all entities (player, npc, objects).

TDG_View:
- The field of view shall be bindable to a entity, so when the entity, like the player, moves
- the view changes with it.

TDG_Background:
- Contains all saved/stored sprite sheet images, which are needed to build the room or background.
 