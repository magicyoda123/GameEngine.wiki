Welcome to the GameEngine wiki!

It is my first Game Engine Library project
Game Engine contains common usefull classes for every game
On the top of Classes there is **GameManager**

**GameManager** class functions:
* **Set up** other engine systems(**[RenderSystem](https://github.com/magicyoda123/GameEngine/blob/master/EngineLibrary/RenderSystem.h)**, **[ResourceLoader](https://github.com/magicyoda123/GameEngine/blob/master/EngineLibrary/Systems/ResourceLoader.h)**, **Scripting**(future), **Physics**(future), **SoundSystem**(future))
* **Create fix number of threads** and put tasks in them from systems by Stack of function pointers that should execute(**[FunctionStack](https://github.com/magicyoda123/GameEngine/blob/master/EngineLibrary/FunctionStack.h)**)
* **Allocate and free memory** for tasks data 