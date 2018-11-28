# Units in FemCad scripting

FemCad works with basic SI units (complete reference see [here](https://en.wikipedia.org/wiki/SI_base_unit)). For any other input one can use the array of units listed below. It basically means that one uses conversion to basic units.

### example
    length := 10 * Unit.mm
    angle := 15 * Unit.deg
    time := 1.5 * Unit.hr

The above examples says that for example variable `angle` has a value of 15 degrees, internally converted into radians by multiplier `Unit.deg` which is `0.01745`.

The array of all units is printed in output with command `Unit.List`.

| Code           | Name                        | Value                   |
|----------------|-----------------------------|-------------------------|
| `Unit.A`       | ampere                      | 1 A                     |
| `Unit.bsh`     | bushel                      | 0.035239072 m³          |
| `Unit.C`       | degree of celsius           | 1 K                     |
| `Unit.cd`      | candela                     | 1 cd                    |
| `Unit.cm`      | centimetre                  | 0.01 m                  |
| `Unit.cm2`     | centimetre square           | 0.0001 m²               |
| `Unit.cm3`     | cubic centimetre            | 1E-06 m³                |
| `Unit.day`     | day                         | 86400 s                 |
| `Unit.deg`     | degree                      | 0.0174532925199433      |
| `Unit.F`       | fahrenheit                  | 0.555555555555556 K     |
| `Unit.ft`      | feet                        | 0.3048 m                |
| `Unit.ft3`     | cubic foot                  | 0.028316846592 m³       |
| `Unit.g`       | gravitational acceleration  | 9.80665 m/s²            |
| `Unit.gr`      | gram                        | 0.001 kg                |
| `Unit.grad`    | grad                        | 0.015707963267949       |
| `Unit.hr`      | hour                        | 3600 s                  |
| `Unit.in`      | inch                        | 0.0254 m                |
| `Unit.in2`     | inch square                 | 0.00064516 m²           |
| `Unit.in3`     | cubic inch                  | 1.6387064E-05 m³        |
| `Unit.K`       | kelvin                      | 1 K                     |
| `Unit.kA`      | kiloampere                  | 1000 A                  |
| `Unit.kg`      | kilogram                    | 1 kg                    |
| `Unit.kg_l`    | kilogram per litre          | 1000 kg/m³              |
| `Unit.kg_m3`   | kilogram per cubic metre    | 1 kg/m³                 |
| `Unit.kip`     | kilopound                   | 4448.22162 kg·m/s²      |
| `Unit.kipft`   | foot-kilopound              | 1355.817949776 kg·m²/s² |
| `Unit.km`      | kilometre                   | 1000 m                  |
| `Unit.km_h`    | kilometre per hour          | 0.277777777777778 m/s   |
| `Unit.kN`      | kilonewton                  | 1000 kg·m/s²            |
| `Unit.kN_m`    | kilonewton per meter        | 1000 kg/s²              |
| `Unit.kN_m2`   | kilonewton per square meter | 1000 kg/m·s²            |
| `Unit.kNm`     | kilonewtonmetre             | 1000 kg·m²/s²           |
| `Unit.kp`      | kilopond                    | 9.80665 kg·m/s²         |
| `Unit.kPa`     | kilopascal                  | 1000 kg/m·s²            |
| `Unit.ksi`     | kilo-pound per square inch  | 6894800 kg/m·s²         |
| `Unit.l`       | litre                       | 0.001 m³                |
| `Unit.lbf`     | pound-force                 | 4.44822162 kg·m/s²      |
| `Unit.lbfft`   | foot-pound                  | 1.355817949776 kg·m²/s² |
| `Unit.lbfin`   | inch-pound                  | 0.112984829148 kg·m²/s² |
| `Unit.lbm`     | pound-mass                  | 0.45359237 kg           |
| `Unit.lbm_ft3` | poud per cubic foot         | 16.0184633739601 kg/m³  |
| `Unit.m`       | metre                       | 1 m                     |
| `Unit.m_s`     | metre per second            | 1 m/s                   |
| `Unit.m_s2`    | metre per second squared    | 1 m/s²                  |
| `Unit.m2`      | metre square                | 1 m²                    |
| `Unit.m3`      | cubic metre                 | 1 m³                    |
| `Unit.mA`      | miliampere                  | 0.001 A                 |
| `Unit.min`     | minute                      | 60 s                    |
| `Unit.mm`      | milimetre                   | 0.001 m                 |
| `Unit.mm2`     | milimetre square            | 1E-06 m²                |
| `Unit.mm3`     | cubic milimetre             | 1E-09 m³                |
| `Unit.MN`      | meganewton                  | 1000000 kg·m/s²         |
| `Unit.MNm`     | meganewtonmetre             | 1000000 kg·m²/s²        |
| `Unit.mol`     | mole                        | 1 mol                   |
| `Unit.MPa`     | megapascal                  | 1000000 kg/m·s²         |
| `Unit.mrad`    | miliradian                  | 0.001                   |
| `Unit.ms`      | milisecond                  | 0.001 s                 |
| `Unit.N`       | newton                      | 1 kg·m/s²               |
| `Unit.N_m`     | newton per meter            | 1 kg/s²                 |
| `Unit.N_m2`    | newton per square meter     | 1000 kg/m·s²            |
| `Unit.nm`      | nanometre                   | 1E-09 m                 |
| `Unit.Nm`      | newtonmetre                 | 1 kg·m²/s²              |
| `Unit.Pa`      | pascal                      | 1 kg/m·s²               |
| `Unit.psf`     | pound per square feet       | 47.8802595 kg/m·s²      |
| `Unit.psi`     | pound per square inch       | 6894.8 kg/m·s²          |
| `Unit.R`       | rankine                     | 0.555555555555556 K     |
| `Unit.rad`     | radian                      | 1                       |
| `Unit.s`       | second                      | 1 s                     |
| `Unit.t`       | metric ton                  | 1000 kg                 |
| `Unit.t_m3`    | ton per cubic metre         | 1000 kg/m³              |
| `Unit.week`    | week                        | 604800 s                |