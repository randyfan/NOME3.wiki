# Generators

### Point

`point id (x y z) endpoint`

Defines a point at the specified `x`, `y`, and `z` coordinates.

### Polyline

`polyline id ( point_idlist ) [closed] endpolyline`

Define a polyline, a chain of piecewise linear segments. You can optionally make it closed, i.e., the last point connects back to the first.
* `point_idlist`: a list of points of the form `point1 point2 ...`

### Face

`face id (point_idlist) [surface surface_id] endface`

Define a face from a list of points. Front face uses counter clockwise winding. Optionally colored.
* `point_idlist`: a list of points of the form `point1 point2 ...`
* `surface_id`: the name of the surface color

### Object

`object id (face1 face2 polyline3...) endobject`

Define a mesh from a list of faces and polylines.

### Mesh

```
mesh id
 face faceId1 ( point_idlist1 ) [surface surface_id1] endface
 ...
 face faceIdN ( point_idlistN ) [surface surface_idN] endface
endmesh
```

Also creates a collection of faces, which can optionally be colored. Faces in a mesh can then be referred to in the rest of the program via a hierarchical name: `id.faceId`. Variable names must be unique within a mesh.
* `faceId`: the name of the face
* `point_idlist`: a list of points of the form `point1 point2 ...`
* `surface_id`: the surface color

### Circle

`circle id (n ro) endcircle`

Defines a circle.
* `n`: the number of line segments
* `ro`: the radius

### Funnel

`funnel id (n ro ratio h) endfunnel`

Defines a funnel.
* `n`: the number of sides
* `ro`: the radius 
* `ratio`: the ratio between the top ring and the bottom ring
* `h`: the height

### Tunnel

`tunnel id (n ro ratio h) endtunnel`

Defines a tunnel.
* `n`: the number of sides
* `ro`: the radius 
* `ratio`: the ratio between the two rings at the ends and the middle ring
* `h`: the height

### Bezier Curve

`beziercurve id ( point_idlist ) slices numSlices endbeziercurve`

Defines a Bezier curve.
* `point_idlist`: a list of control points of the form `point1 point2 ...`
* `numSlices`: the number of slices by which the Bezier curve is sampled

### B-Spline

`bspline id (point_idlist) order numOrder slices numSlices endbspline`

Defines a B-spline.
* `{order}`: an integer that specifies the B-spline's order to be `{order}`
* `point_idlist`: a list of control points of the form `point1 point2 ...`
* `numSlices`: the number of points that will appear on the curve
* Number of control points must be greater than or equal to `{order}`
* For closed curves, control points must have at least `{order}` - 1 repeats

# Scene Graph

### Instance

`instance name generator_or_group [rotate (x y z) (degree)] [scale (x y z)] [translate (x y z)] endinstance`

Creates an instance of geometry. You can optionally rotate, scale, or translate the instance.
* `mesh_id`:  the name of the primitive object or group that will be instantiated
* `degree`: the angle of rotation on the axes specified

### Surface

`surface id (r g b) endsurface`

Defines a surface color. `r`, `g`, and `b` specify the RGB values of the color in the range [0, 1]

### Group

```
group id
 instance id1 object_id1 [surface surface_id] endinstance
 ...
 instance idN object_idN [surface surface_id] endinstance
endgroup
```

Defines a collection of instances of primitive objects or other groups. Groups are the most
general construct to introduce hierarchy into the shape description.
* `id`: the name of the instance
* `object_id`: the name of the object to be instantiated
* `surface_id`: the surface color

# Numerical Parameters and Sliders

### Bank

```
bank bankID  
 set setID1 value1 start1 end1 stepSize1  
 ...  
 set setIDN valueN startN endN stepSizeN  
endbank
```

Allows the user to change any numerical value in the NOME file through a slider in the GUI.  
* `setID`: the variable to be parameterized
* `value`: the initial value of the slider
* `start`: the lower bound of the slider
* `end`: the upper bound of the slider
* `stepSize`: the incremental step size of the slider

# Settings

### Background/Foreground

`background surface surface_id endbackground`

Defines a color for the background of the scene in the GUI.
* `surface_id`: the desired color


`foreground surface surface_id endforeground`

Defines a color for the foreground of the scene in the GUI.
* `surface_id`: the desired color

### Inside/Outside Faces

`insidefaces surface surface_id endinsidefaces`

Defines a color for the inside of the faces.
* `surface_id`: the desired color  
  
`outsidefaces surface surface_id endoutsidefaces`

Defines a color for the outside of the faces.
* `surface_id`: the desired color

### New Syntax (unstable)

`surface id color (r g b) endsurface`

Added `color` keyword.

`(point p0 position=[$p.scl 0 0])`

Parentheses are placed around commands to eliminate use of the tail keyword. The position of a point is specified explicitly with `position=` followed by the coordinate triple in square brackets (to avoid confusion).

`(face f0 point_list=[p0 p1 p2])`

Generators with lists of points use the `point_list=` followed by a list of points in a similar form to the coordinate triple above.

```
(mesh meh
	(face f1 point_list=[p2 p1 p3])
)
```

Within the mesh, subcommands are also wrapped in parentheses.
 
