A short indroduction to my code structure and class arrangement.
It is split in two programs, which can be executed by using/not using "-e" as command line argument.

- TDG_Game
  - TDG_FileHandler
  - TDG_EventHandler
  - TDG_Window
  - TDG_GameBoard
    - TDG_View
    - TDG_Background
    - TDG_EntityHandler

- TDG_RoomEditor
  - TDG_EditorBoard
    - TDG_Mouse
    - TDG_EditorGUI


# Class info for TDG_Game: 
TDG_EventHandler:
   - Get window commands, like close game (esc).
   - TDG_Player uses it for catching the movement input.

TDG_Window:
- Contains important information about the window, renderer, fps etc.

TDG_GameBoard:
 - Its left upper corner has the position of (0,0).
 - Every entity or the field of view depends on its position.
 - All used position shall be greater than zero (x and y coordinate).
 - Render background and all entities (player, npc, objects).

TDG_View:
- The field of view shall be bindable to a entity, so when the entity, like the player, moves
  the view changes with it.

TDG_Background:
- Contains all saved/stored sprite sheet images, which are needed to build the background.

TDG_EntityHandler:
- Is a self sorting list of entities. Provides depth rendering because of sorting the list.
- 2 Threads ensure a timed animation and motion flow.
 
# Class info for TDG_RoomEditor:
TDG_RoomEditor:
- A thread handles the input from the command line (get instructions like: load, create, save a room).
 
TDG_EditorBoard:
- Does nearly the same as TDG_GameBoard.

TDG_Mouse:
- Handles the mouse input for the editor.

TDG_EditorGUI:
- Manages the graphical user interface elements, like the tile bar, within the editor.