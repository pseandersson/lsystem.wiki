# Welcome to the lsystem wiki!
The lsystem repository provides a simple implemntation of Lindermayer System, or [L-System](https://en.wikipedia.org/wiki/L-system) in [python](http://www.python.org).
L-System's are commonly used to create procedural geometries such as trees and plants and could be utilized to much more.
The python code is developed upon the [NumPy](http://www.numpy.org) and [pyglet](https://bitbucket.org/pyglet/pyglet/wiki/Home) python-libraries, where the first is to make simple math operations and the latter is for visualization.

![](https://github.com/pseandersson/lsystem/blob/wiki-resources/images/Flower.png?raw=true)

## Current features (example)
* Simple L-System (F->F+fF-fF-)
* Subscription support (F_L->F_R+F_L)
* Figures (L->LRLRLR)
* Branching (F->FF[+F+F])
* 3-Dimensional
* Polygons (FFff{fff-ff-f})
* Stochastic rules (F-prob0.5->FF[+F+F+F]; F-prob0.5->FF[-F-F-F])
* Conditional (a< b > c -> ABC)
* Parametric description (A(x,y):x+y>0->A(x+1,y*0.5)F(0.5*(x+y))

### Visualizer
* View-manipulator (zoom, rotate,pan)
* Lines, Polygon

## TODO
* Tesselation of L-System
* UV/Material
* Export to Alembic
* Animation