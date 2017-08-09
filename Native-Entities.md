## List of native entities
1. Point
2. Vertex
3. Vector
3. Curve
4. Area
5. Volume

## Point 3D
p1 := Fcs.Geometry.Point3D(0,0,1)

* point is not displayed (unlike vertex), point is intended to be used further (not on its own)

### input of point using point, multiplier and vector
p2 := p1 * 1 * vv1

## Vertex 3D
v1 := Fcs.Geometry.Vertex3D(0,0,0)
or
v1 := Fcs.Geometry.Vertex3D(p1)
or
vertex {v1} xyz 0 0 0

