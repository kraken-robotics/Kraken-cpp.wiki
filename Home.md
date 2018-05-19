Kraken-cpp is a port of the java library [Kraken](https://github.com/PFGimenez/The-Kraken-Pathfinding)

# Port order

- configuration lib [#3](../issues/3)
- data structures [#1](../issues/1)
- obstacles [#2](../issues/2)
- navmesh
- D* lite
- memory pools
- tentacles : Bezier and clothoids
- A*
- multithreading
- autoreplanning
- API utilisateur

# Code style

- English is the mandatory langage.
- The code must comply with [ROS style guide](http://wiki.ros.org/CppStyleGuide).
- You should use stream only in `#if DEBUG` preprocessor directives.
- You should not use the C libraries.