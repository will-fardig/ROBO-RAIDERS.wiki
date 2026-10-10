# UI Mockups

<img width="1280" height="720" alt="image" src="https://github.com/user-attachments/assets/9d3845b9-cfed-41d8-b737-96130b1e321e" />
<img width="1280" height="720" alt="image" src="https://github.com/user-attachments/assets/68d8c6c7-d5ad-4b8e-9c99-87c4d40dfaa6" />

Above are our UI mockups for the title screen and for basic gameplay UI. Our game needs a simple title screen without many frills, but it needs to show off the personality of the game. The basic gameplay UI is more telling of the mechanical aspects of the game: a visual health bar tracker including health NUMBERS (as that number may increase during the game, so players will want to know their total), a wave counter and timer, and the amount of collected Scrap.

# UML Component Diagram

<img width="993" height="505" alt="classdiagram drawio" src="https://github.com/user-attachments/assets/2e7bcaa4-2a95-4616-b53c-ddaa68c919f6" />

Our component diagram shows a high level view of our main systems. It represents the connections between all existing systems as they relate directly to the player. The AI model sits outside the system as it will be connected via Unity Sentis and by extension is easy to switch in and out (represented by the port icon between itself and the rest of the system).

# UML Class Diagrams

<img width="593" height="490" alt="image" src="https://github.com/user-attachments/assets/506cd0c3-2e1d-4f29-b75c-7b5965673d48" />

Here is a high-level overview of the main class of the system. It extends out and has skeletons for each of the classes we will be representing the full scope of in the diagrams below.

## Enemy
<img width="795" height="424" alt="classdiagram drawio (1)" src="https://github.com/user-attachments/assets/86d29420-1e43-409e-a3a1-83576005b0bc" />

The above class diagram represents the Enemy class as it relates to the Spawners that create it, the Scrap that it drops, and the two subclasses of enemy (Elite and Ranged) that can be applied to Enemy.

## UIManager
<img width="1423" height="732" alt="image" src="https://github.com/user-attachments/assets/7f746638-0395-461c-9314-0c0fa440d3a2" />

Our UIManager class handles the UI for our upgrade menus, the player HUD, the pause menu, and the main menu as they relate to GameManager. As the UIManager is responsible for all of the other interfaces, its controller must be broad enough to encompass all of those other parts.

## Player
<img width="1854" height="1634" alt="image" src="https://github.com/user-attachments/assets/9b48a3a4-63f6-45a6-bcc3-19e60fde6edd" />

Here we have represented the Player class in a much more zoomed-in method as they pertain to enemies and some of the customization options for the game. The Perk and Skin classes show modifications to the base Player class, while Enemy can deal damage to the player and the RangedWeapon can be equipped to the player.

## CharacterAnimationController
<img width="859" height="742" alt="image" src="https://github.com/user-attachments/assets/94e4aed8-ba68-45f7-b1ae-2210dcfb9ebc" />

Lastly we have a controller class shown for the character's animations and the camera framing. Centering on CharacterAnimationController allows us to represent how the animation state machines built in to Unity's engine help us access the character rigs and apply sprite visuals over the top of the moving parts.
