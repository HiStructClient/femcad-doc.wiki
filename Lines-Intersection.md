By calling Fcs.Geometry.Intersection.Lines( AB_1, AB_2 ) with input parameters line segments AB_1 and AB_2, we can obtain transversal line defined by points P1 and P2 (intersection points of the AB input lines).

If the P1 and P2 are the same, the AB lines cross each other.

Parameters t1 and t2 are defined:

        P1 = A1 + t1 * (B1-A1)
        t1 is 0 for point A1 and 1 for B1.



All the variables available are:


        public double t1;
        public point3D A1;
        public point3D B1;
        public point3D P1;

        public double t2;
        public point3D A2;
        public point3D B2;
        public point3D P2;

        public bool Exists;
        public bool AreParallel => !Exists;
        public bool AreOrthogonal => Space.IsZero((B1 - A1).GetNormalized() | (B2 - A1).GetNormalized(), Space.ZeroCurveParam);
        public bool AreColinear => AreParallel && Space.IsZeroDistance(Distance);

        public vect3D V1 => B1 - A1;
        public vect3D V2 => B2 - A2;

        public double Distance;

        AreOrthogonal, 
        AreaColiear,
        AreInternalNonEndParameterOnCurve()

