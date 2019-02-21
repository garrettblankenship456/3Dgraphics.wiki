## RenderObject is a parent class for multiple subclasses

RenderObject is a 3d object that uses vertices however a subclass can be provided to automatically fill out the vertices needed.

The function _populateVertices() is used when no vertices have been provided to the constructor.
You can make a custom object with pre-defined vertices by making a subclass and overriding _populateVertices()