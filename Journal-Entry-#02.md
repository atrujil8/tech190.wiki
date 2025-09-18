# 9/11/2025 Class #2 Notes
### How to Make a Backup
* Go to Unity Hub
* Click the 3 dots on next to the project name
* Click "Show in Explorer"
* Compress the entire folder as a ZIP file
* Upload to OneDrive
### Misc. Notes
* Unity Documentation is good for solving issues
* LTS stands for Long Term Support

# Flappy Bird Development
Building on top of Journal Entry #01,
* Created game object Pipe
  * Added Child, Top Pipe
* Added Sprite Renderer and Box Collider to TopPipe
  * Applied PencilPipe Asset, and adjusted the sizing of the asset & hitbox
* Duplicated TopPipe
* Added Script to Parent Pipe
* Added Code to Script
  * Pipes were moving too fast, which was fixed with adding `* Time.deltatime`
* Added Pipe Object as a Prefab
* Deleted original pipe object
* Created new game object Pipe Spawner
* Added Script to Pipe Spawner
* Added Code to the Script
  * Function to spawn the pipes
  * Timer for the intervals in between pipes
* Added Code to destroy pipes when they went off screen

* Added UI
  * Score
* Added Logic Manager
  * Add Score
* Added Middle Game Object to Pipe, for the collider to add points when hit
* Added Misc. Future Proofing Code
* Added Tags & Layers
* Added Game over screen & death logic
* Added extra logic from bonus stuff in video
* Finished, Explanation in this video:

https://github.com/user-attachments/assets/de2bcfa8-15f3-4951-9675-f79e471e5f3a

# Idea Brainstorming for Final
* Balatro inspired game
  * Checkers
  * Chess
  * Risk
  * Battleship
  * Othello
  * Battleship
  * TCG
  * Risk
  * Tarot
* Apothecary Simulator (I would like to learn more about apothecaries)
* Trash/Recycling Game (Gachiakuta Inspired)
  * Theme: Everything has value, even trash
* Exploration Game, Cozy Game, Fantasy (Frieren Inspired)
  * Theme: Taking Time to Enjoy the Little Things
* Apothecary Diaries Themed Mario Game (Maomaio & Princess Averagetoadstool lol)
* Kingdom Hearts Remake (KH1 Probably)

# Textbook Notes
## Level 3 - Writing the Story (I got lazy so I'm just uploading pictures lol)
![1000002457](https://github.com/user-attachments/assets/cb00666a-36e0-4468-b77c-f3019cd8e974)
![1000002458](https://github.com/user-attachments/assets/ad31ef14-8346-48b6-8888-21f638c16471)

## Credits
* Textbook - Level Up! 2nd Edition by Scott Rogers
* Flappy Bird Unity Tutorial by Game Maker's Toolkit [The Unity Tutorial For Complete Beginners](https://www.youtube.com/watch?v=XtQMytORBmM)