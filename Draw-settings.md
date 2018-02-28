There is a dedicated panel in FemCad called "View" that manages the draw setting of the scene. This means one can disable/enable drawing of some particular blocks (e.g. vertexes, solids, linear tractions, ...), change colours, define line styles and adapt various other setting.

![](https://github.com/HiStructClient/femcad-doc/blob/master/_pic/FemCAD_2018-02-23_09-30-56.png)

Any setting can be saved in *.fcsdrs file and manually overwritten in any text editor. The content of *.fcsdrs file looks like follows:
![](https://github.com/HiStructClient/femcad-doc/blob/master/_pic/notepad_2018-02-23_09-32-33.png)

## Use of FCSDRS files

1. Fcsdrs file is determining the view of any picture in reports. There is a specification of particular *.fcsdrs file in the ImageRenderer
![](https://github.com/HiStructClient/femcad-doc/blob/master/_pic/Code_2018-02-23_09-44-29.png)

> Note: This *.fcsdrs file is used when there is no specific draw setting file for the Fcm itself. In case there is/are draw setting file/s already in use for the particular gblock (see below) the one mentioned above is not important (in other words - gblock's own fcsdrs is the determining one, if defined).


2. Fcsdrs file can also define view of any gblock within one model, as there is optional parameter in gblock definition

![](https://github.com/HiStructClient/femcad-doc/blob/master/_pic/IMG_13022018_115218_0.png)

> Note: when there is no fcsdrs file defined the global one is used

> Note: it is suggested to type absolute path to the file to avoid errors _(gblock {gb1} ... ... fcsdrs (Fcm.GetFileNamePath("file.fcsdrs")) parameters ..._
