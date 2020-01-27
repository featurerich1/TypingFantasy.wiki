# JS Project Proposal: Typing Fantasy 
### Background
Typing Fantasy is a game in the spirit of Typeracer and other touch typing apps. The rules are the faster you type the faster you go. This will be outlined in the Functionality & MVP and Bonus Features sections.

Functionality & MVP
Users will be able to: 
1. Start, pause, and reset the game board
1. Select difficulty of speed and typed words

### In addition, this project will include:

* An About modal describing the rules of the game
* A production README
* Wireframes

This app will consist of a single screen with game board, game controls, and nav links to the Github, my LinkedIn, and the About modal. Game controls will include Start, Stop, and Reset buttons as well as a slider to control the speed. Additionally, a drop-down will be added to the Controls to toggle between different rule sets (again, see Bonus Features).


Architecture and Technologies

This project will be implemented with the following technologies:

JavaScript for game logic,
Canvas for the rendering of the board,
Browserify to bundle js files.
In addition to the entry file, there will be three scripts involved in this project:

board.js: this script will handle the logic for creating and updating the necessary word.js elements and rendering them to the DOM. Also it will render the graphic showing the race.

word.js: this lightweight script will house the constructor and update functions for the word objects. Each word will contain an alive-state and word spelling. 

### Implementation Timeline
Day 1: Setup all necessary Node modules, including getting webpack up and running and Canvas rendering basic shapes. Goals for the day:

Get a green bundle with Browserify
Learn enough to render an object to represent player

Day 2: Dedicate this day to learning the canvas API. First, build out the word object to connect to the Board object. Then, use board.js to create and render at least a word. Build in the ability to toggle the live/dead states on successful typing for each word. Goals for the day:

Complete the word.js module (constructor, update functions)
Render a shape to represent the word
Make the word disappear after its alivestate is set to dead

Day 3:  Build out modular functions for handling the different render conditions. Incorporate the game logic into the Board.js rendering. Goals for the day:

Have a functional render of the board

Day 4: Install the controls for the user to interact with the game. Style the frontend, making it polished and professional. Goals for the day:

Create controls for game speed, difficulty, start, and gameover
