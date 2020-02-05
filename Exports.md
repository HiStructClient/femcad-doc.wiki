HiStruct is capable of creating export files.

...

From Visual code, its possible to generate exported files with the help of _#fli_report VariableName_ command.

    DxfSettings            = Fcs.Dxf.ExportSettings{ 
          ExportHierarchy = False,
          PreserveHierarchy = (
             "gbOpenings"
             + ";;gbMainBuildingBaseShapeModel"
             + ";;gbBuildingExtensionsBaseShapeModels"
             + ";;gbStemSolidsWithOpenings"
             + ";;gbStructure"
             + ";;gbSheetingModel"
             + ";;gbFlashing"
             + ";;gbWallAccessories_pis"
             + ";;gbDownSpouts_pis"
             + ";;gbLogoLabels_pis"
             + ";;gbBaseSlab"
             + ";;gbGeometryDimensions"
             + ";;gbXyMark"
          ),
       },