Here is a short list with a brief description of the engine's functions:

***

* `Ara.drawSky([skyColor], [groundColor], <pitch>)`
Rendering the background in the form of sky and earth. The height of the horizon in the screen space is calculated automatically depending on the viewing angle of the camera and its vertical angle (pitch)

* `Ara.update([model], [mat])`
Applies a matrix to each vertex. The matrix is applied assuming that the W component of each vertex is equal to 1, and after application, W division is performed. The result of the function is a table of vertices with points x y z w as well as their results without normalization into screen space and division W: x2 y2 z2 (In general, the function code is quite self-explanatory)

* `Ara.drawPoints([vertices], <color>, <radius>)`
Displays the vertices of the model. If the radius and color are not specified, the default values from the config are used.

* `Ara.drawPolys([vertices], [faces])`
Displays the polygons of the model using textures and Z clipping.

* `Ara.drawWireframe([vertices], [faces], [color])`
Displays the frame of the model. Please note that the rear sides are not rejected. If no color is specified, the default value from the config is used.


