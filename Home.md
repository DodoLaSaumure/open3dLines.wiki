Welcome to the open3dLines wiki!

[[images/monkey.png]]


This engine is absolutely not comparable to engines like openGL, but it tries to be accessible for understanding, for didactic purposes, without looking for performance. This is also why it is written in Python: a simple to read language, without looking for performance or speed of execution.

To work, the engine needs a model.
Here, the model is made of 3D lines, which can be created or imported from triangles from an stl file for example

The engine also needs a camera.
This camera is placed in the model frame of reference. It has a position x,y,z, and it is oriented according to a "norm" direction perpendicular to its vision plane.

Finally, the engine needs a view, the 2D view of the objects projected in the vision plane of the camera, with the coordinates of the pixels displayed on the screen. In this example we use the graphical library wxPython, which is a prerequisite for the execution of the complete code, but is not presented in this page, and is not necessary for the understanding of this page.

The different algebraic operations on matrices are not detailed in this page (multiplication, addition, inversion, scalar product, vector product, etc..) These operations will be the subject of later articles.

Architecture:
The program is built around :
- a "model" class
- a "camera" class, which essentially contains its position and its view, as well as the few methods that allow to pass from the coordinates of the model to the coordinates of the view.
- the different panels of the graphic library, which play the role of controllers between the user display and its keyboard/mouse interactions.
- A "geometry" class not presented in the article contains the different geometric and mathematical objects of the model: Matrices, Vectors, Lines, Points2d, Points3d, and different methods that can be applied between these objects: Rotations, translations, distances, matrix inversion, etc.

Translated with www.DeepL.com/Translator (free version)