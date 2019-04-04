Since 4.2019, FemCad has possibility to add hinges to beam. The hinge can be fully flexible (Free) or it can have defined stiffness (Semistiff). The basic hinges definitions are:

    Fcs.Beam.Hinge.Nx
    Fcs.Beam.Hinge.Vy
    Fcs.Beam.Hinge.Vz
    Fcs.Beam.Hinge.Mx
    Fcs.Beam.Hinge.My
    Fcs.Beam.Hinge.Mz

    Fcs.Beam.Hinge.SemiNx(k[N/m])
    Fcs.Beam.Hinge.SemiVy(k[N/m])
    Fcs.Beam.Hinge.SemiVz(k[N/m])
    Fcs.Beam.Hinge.SemiMx(k[Nm/rad])
    Fcs.Beam.Hinge.SemiMy(k[Nm/rad])
    Fcs.Beam.Hinge.SemiMz(k[Nm/rad])

Hinges can be added together:

    HingeHead := Fcs.Beam.Hinge.Mz + Fcs.Beam.Hinge.My + Fcs.Beam.Hinge.SemiMx(k[Nm/rad])
(if there are two parameters for one direction, they are added anyway).

A few predefined hinges are:

    Fcs.Beam.Hinge.None
    Fcs.Beam.Hinge.Full   - all the rotations are free
    Fcs.Beam.Hinge.Bend   - only My and Mx are free
    Fcs.Beam.Hinge.FreeRotation(bool,bool,bool)
    Fcs.Beam.Hinge.Dof.Free
    Fcs.Beam.Hinge.Dof.Stiff
    Fcs.Beam.Hinge.Dof.Semistiff(double)

Hinges are then passed to _beam_ as a optional parameter:

    FcsHinges := Fcs.Beam.Hinges{
      Head := Fcs.Beam.Hinge.None,
      End  := Fcs.Beam.Hinge.None,
    }

beam {b1} type Frame curve {c1} xsection {cross_section1} hinges (FcsHinges)