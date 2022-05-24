## List of native entities
1. [Point](#point-3d)
2. [Vertex](#vertex-3d)
3. [Vector](#vector-3d)
4. [Matrix 33](#matrix-33)
5. [Local coordinate system](#local-coordinate-system)
6. [Curve](#curve)
7. [Area](#area)
8. [Volume](#volume)

## Point 3D
<pre>p1 = <b>Fcs.Geometry.Point3D</b>(0, 0, 1)</pre>

* point is intended to be used further (not on its own, as vertex for example)

```
# input of point using point, multiplier and vector
p2 = p1 * 1 * vv1
```

## Vertex 3D
<pre>
v1 = <b>Fcs.Geometry.Vertex3D</b>(0, 0, 0)

# or
v1 = <b>Fcs.Geometry.Vertex3D</b>(p1)

# or
<b>vertex</b> {v1} <b>xyz</b> 0 0 0
</pre>

Only the third possibility above displays vertex graphically, the two above not (althought they are handeled in the same manner in further code.

## Vector 3D
<pre>
vv1 = <b>Fcs.Geometry.Vector3D</b>(1, 0, 0)
</pre>

## Matrix 33
<pre>
myMatrix33 = <b>Fcs.Geometry.Matrix33<b/>(vv1, vv2, vv3)
</pre>

## Local coordinate system

### LCS by transformation matrix
<pre>
lcs = <b>Fcs.Geometry.Lcs</b>(p1, myMatrix33)

# or
<b>lcs</b> {LCS1} <b>origin</b> {v1} <b>matrix</b> 0 0 0 0 0 0 0 0 0
</pre>

Example of advanced syntax:
<pre>
lcs = Fcs.Geometry.Lcs(
   Fcs.Geometry.Point3D(1,0,1),
   Fcs.Geometry.Matrix33( 
       Fcs.Geometry.Vector3D(1,0,0),
       GCS.Axes.Z, 
       GCS.Axes.Y
   )
)
</pre>

### LCS by translating coordinate system
<pre>
lcsOne = <b>GCS.Tx</b>(1)<b>.Ty</b>(2)<b>.Tz</b>(3)
</pre>

### LCS by rotating coordinate system
<pre>
lcsTwo = <b>GCS.Rx</b>(PI/2)<b>.Ry</b>(PI)<b>.Rz</b>(-PI/4)
</pre>


### LCS by two points
Creates Lcs with direction of X axis defined by two points:
<pre>
lcsThree = FCS.Geometry.Tools.CreateDefaultLcsByTwoPoints( 
   Fcs.Geometry.Point3D( 0,  0,  0 ) ,   # origin point
   Fcs.Geometry.Point3D( Fx,  Fy,  Fz )  # point in X axis direction
)
</pre>

Creates Lcs with two points and Z axis vector:
<pre>
lcsFour = FCS.Geometry.Tools.CreateDefaultLcsByTwoPointsAndZ( 
   Fcs.Geometry.Point3D( 0,  0,  0 ), # origin point
   Fcs.Geometry.Point3D( 0,  1,  0 ), # point in X axis direction
   GCS.Axes.Z,                        # Z axis direction
)  
</pre>

## Curve

### Line
<pre>
<b>curve</b> {c1} <b>vertex</b> {v1} {v2}
</pre>

### Polyline
<pre>
# polyline without roundings
<b>curve</b> {c1} <b>filletedpoly radiusmultiplier</b> 0 <b>vertexes</b> {a1} {a2} {a3} {a4} {a1} <b>fillets</b> 1 1 1 1 1

# polyline with rounding
<b>curve</b> {c1} <b>filletedpoly radiusmultiplier</b> 1 <b>vertexes</b> {a1} {a2} {a3} {a4} {a1} <b>fillets</b> r1 r2 r3 r4 r5
</pre>

Alternative definition of curve using items array (with layer definition):
<pre>
a = 1.00 
b = 1.03

layer {koko} color (Black)

vertex {v1} xyz -a/2 -b/2 0
vertex {v2} xyz  a/2 -b/2 0
vertex {v3} xyz  a/2  b/2 0
vertex {v4} xyz -a/2  b/2 0

itemsArray = [
   {Vertex = v1, Radius = 1 },
   {Vertex = v3, Radius = 1 },
   {Vertex = v4, Radius = 1 },
   {Vertex = v2, Radius = 1 },
   {Vertex = v1, Radius = 1 },
]

curve {c5} filletedpoly items (itemsArray) radiusmultiplier 0.1 layer (koko)
</pre>

## Area
<pre>
<b>area</b> {a1} <b>boundary curve</b> {c1} <b>mapping Auto</b>
# or
<b>area</b> {a2} <b>boundary curve</b> +101 +102 +103+ 104 <b>mapping Auto</b>
# or area with opening
<b>area</b> {a3} <b>boundary curve</b> +1 +2 <b>opening curve</b> -3 -4 <b>mapping Auto</b>
</pre>

<b>Note:</b> Surface of the area can be calculated using any of the following two functions:
<pre>
surface = a1.GetArea()
# or
surface = a.MeasureArea()
</pre>

## Volume
<pre>
<b>volume</b> 1 <b>prism</b> {a1} {a2}
</pre>
