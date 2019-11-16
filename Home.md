# BaseWebGL
This wiki page will provide information for the code of the Base-Web-GL example project.

## WebGL Structure
WebGL handles graphics for games and applications by connecting to a "canvas" from the HTML page, calculating the different shapes and images for the "game environment," and then drawing them to the canvas one frame at a time.

_TODO: diagram for webgl structure_

### WebGL Components
* Canvas: section in HTML page that will display the game/application
* Program: graphics engine that will handle all the processing for the computer graphics
* Vertex Shader: script that handles calculations for the position of the vertices (points) in the virtual environment
* Fragment Shader: script that handles the calculations for the color/lighting of the objects and their pixels in the virtual environment

### Setting up a WebGL program
1. Load and setup HTML's canvas
2. Setup simple Vertex Shader & Fragment Shader
3. Initialize WebGL Graphics Program
4. Setup Objects To Draw
5. Create Draw Loop

_TODO: add details with code snippets (add diagrams where needed)_