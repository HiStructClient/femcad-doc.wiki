# Units in FemCad scripting

FemCad works with basic SI units (complete reference see [here](https://en.wikipedia.org/wiki/SI_base_unit)). For any other input one can use the array of units listed below. It basically means that one uses conversion to bacis units

### example
    length := 10 * Unit.mm
    angle := 15 * Unit.deg
    time := 1.5 * Unit.hr

The above examples says that for example variable _angle_ has a value of 15 degrees, internally convered into radians by multiplier Unit.deg which is 0.01745....

The array of units is printed in output with command _Unit.List_ 

**[**

  **rad [radian] (1 rad = 1 ),**

  **mrad [miliradian] (1 mrad = 0.001 ),**

  **deg [degree] (1 deg = 0.0174532925199433 ),**

  **grad [grad] (1 grad = 0.015707963267949 ),**

  **m [metre] (1 m = 1 m),**

  **nm [nanometre] (1 nm = 1E-09 m),**

  **mm [milimetre] (1 mm = 0.001 m),**

  **cm [centimetre] (1 cm = 0.01 m),**

  **km [kilometre] (1 km = 1000 m),**

  **in [inch] (1 in = 0.0254 m),**

  **ft [feet] (1 ft = 0.3048 m),**

  **m2 [metre square] (1 m2 = 1 m2),**

  **mm2 [milimetre square] (1 mm2 = 1E-06 m2),**

  **cm2 [centimetre square] (1 cm2 = 0.0001 m2),**

  **in2 [inch square] (1 in2 = 0.00064516 m2),**

  **m3 [cubic metre] (1 m3 = 1 m3),**

  **mm3 [cubic milimetre] (1 mm3 = 1E-09 m3),**

  **cm3 [cubic centimetre] (1 cm3 = 1E-06 m3),**

  **in3 [cubic inch] (1 in3 = 1.6387064E-05 m3),**

  **ft3 [cubic foot] (1 ft3 = 0.028316846592 m3),**

  **bsh [bushel] (1 bsh = 0.035239072 m3),**

  **l [litre] (1 l = 0.001 m3),**

  **N [newton] (1 N = 1 kg·m/s2),**

  **kN [kilonewton] (1 kN = 1000 kg·m/s2),**

  **MN [meganewton] (1 MN = 1000000 kg·m/s2),**

  **kp [kilopond] (1 kp = 9.80665 kg·m/s2),**

  **lbf [pound-force] (1 lbf = 4.44822162 kg·m/s2),**

  **kip [kilopound] (1 kip = 4448.22162 kg·m/s2),**

  **Nm [newtonmetre] (1 Nm = 1 kg·m2/s2),**

  **kNm [kilonewtonmetre] (1 kNm = 1000 kg·m2/s2),**

  **MNm [meganewtonmetre] (1 MNm = 1000000 kg·m2/s2),**

  **lbfin [inch-pound] (1 lbfin = 0.112984829148 kg·m2/s2),**

  **lbfft [foot-pound] (1 lbfft = 1.355817949776 kg·m2/s2),**

  **kipft [foot-kilopound] (1 kipft = 1355.817949776 kg·m2/s2),**

  **Pa [pascal] (1 Pa = 1 kg/m·s2),**

  **kPa [kilopascal] (1 kPa = 1000 kg/m·s2),**

  **MPa [megapascal] (1 MPa = 1000000 kg/m·s2),**

  **psi [pound per square inch] (1 psi = 6894.8 kg/m·s2),**

  **psf [pound per square feet] (1 psf = 47.8802595 kg/m·s2),**

  **ksi [kilo-pound per square inch] (1 ksi = 6894800 kg/m·s2),**

  **N_m [newton per meter] (1 N_m = 1 kg/s2),**

  **kN_m [kilonewton per meter] (1 kN_m = 1000 kg/s2),**

  **N_m2 [newton per square meter] (1 N_m2 = 1000 kg/m·s2),**

  **kN_m2 [kilonewton per square meter] (1 kN_m2 = 1000 kg/m·s2),**

  **kg [kilogram] (1 kg = 1 kg),**

  **gr [gram] (1 gr = 0.001 kg),**

  **t [metric ton] (1 t = 1000 kg),**

  **lbm [pound-mass] (1 lbm = 0.45359237 kg),**

  **kg_m3 [kilogram per cubic metre] (1 kg_m3 = 1 kg/m3),**

  **t_m3 [ton per cubic metre] (1 t_m3 = 1000 kg/m3),**

  **kg_l  [kilogram per litre] (1 kg_l  = 1000 kg/m3),**

  **lbm_ft3 [poud per cubic foot] (1 lbm_ft3 = 16.0184633739601 kg/m3),**

  **s [second] (1 s = 1 s),**

  **ms [milisecond] (1 ms = 0.001 s),**

  **min [minute] (1 min = 60 s),**

  **hr [hour] (1 hr = 3600 s),**

  **day [day] (1 day = 86400 s),**

  **week [week] (1 week = 604800 s),**

  **A [ampere] (1 A = 1 A),**

  **mA [miliampere] (1 mA = 0.001 A),**

  **kA [kiloampere] (1 kA = 1000 A),**

  **C [degree of celsius] (1 C = 1 K),**

  **K [kelvin] (1 K = 1 K),**

  **F [fahrenheit] (1 F = 0.555555555555556 K),**

  **R [rankine] (1 R = 0.555555555555556 K),**

  **mol [mole] (1 mol = 1 mol),**

  **cd [candela] (1 cd = 1 cd),**

  **m_s [metre per second] (1 m_s = 1 m/s),**

  **km_h [kilometre per hour] (1 km_h = 0.277777777777778 m/s),**

  **g [gravitational acceleration] (1 g = 9.80665 m/s2),**

  **m_s2 [metre per second squared] (1 m_s2 = 1 m/s2)**

**]**

