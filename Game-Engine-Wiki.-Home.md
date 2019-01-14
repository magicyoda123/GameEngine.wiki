Welcome to the GameEngine wiki!
It is my first Game Engine Library project
Game Engine contains common usefull classes for every game
On the top of Classes there is **GameManager**

**GameManager** class functions:
* **Set up** other engine systems(**RenderSystem**, **ResourceLoader**, **Scripting**(future), **Physics**(future), **SoundSystem**(future))
* **Create fix number of threads** and put tasks in them from systems by Stack of function pointers that should execute
* **Allocate and free memory** for tasks data 