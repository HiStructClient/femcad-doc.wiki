## Dragging info object example
```
draggingInfo = {
   # list of available transformations
   transformations = [
      {
         type = "translateX",
         parameterName = "pos_localX",
         parameterUnitDivider: 1,
         min = -20,
         max = 30,
         step = 0.05,
         snapingOrdValues = [0, 5, 10, 15]
      },
      {
         type = "translate",
         parameterName = "pos_globalY",
         parameterUnitDivider: 1,
         direction = [0, 1, 0],
         min = -100,
         max = 100,
         step = 0.5
      },
      {
         type = "scaleX",
         parameterName = "width",
         parameterUnitDivider: 1,
         min = 2,
         max = 12,
         step = 1
      }
   ],

   # origin of LCS
   referencePointArr = [2, 4.5, 6],

   # LCS axes
   x = [1, 0, 0], 
   y = [0, 1, 0],
   z = [0, 0, 1],

   # definition of snapping to other objects
   snap = {
      id = "Road",
      targetFilter = ["Road", "Silo", "Cone"],
      customSnapLines = [[[0, 0, 0], [1, 0, 0]], [[1, 0, 0], [1, 1, 0]]]
   },

   # bounding box corner points
   boundingBox = {
      min = [-1, -1, -1],
      max = [1, 1, 1]
   },

   # configuration of edit box behavior and appearance
   visualConfig = {
         disableRealTimeTranslate = False,
         disableRealTimeScale = True,
         editMode = "advanced",
   }   
}
```

## Data model

```ts
interface ITransformationDefinition {
    transformations: ITransformation[];
    referencePointArr: [number, number, number];
    boundingBox: { min: [number, number, number], max: [number, number, number] };
    x: [number, number, number];
    y: [number, number, number];
    z: [number, number, number];
    snap?: {
        id?: string,
        targetFilter?: string[],
        customSnapLines?: [number, number, number][][],
    };
    visualConfig?: {
        disableRealTimeTranslate?: boolean,
        disableRealTimeScale?: boolean,
        disableRealTimeRotate?: boolean,
        editMode?: "disabled" | "simple" | "advanced",
    };
}

interface ITransformation {
    type?: TransformationType;
    parameterName?: string;
    parameterUnitDivider?: number;
    value?: number;
    step?: number;
    useMinMax?: boolean;
    min?: number;
    max?: number;
    snapingOrdValues?: number[];

    direction?: number[];
}

type TransformationType = "translateX" | "translateY" | "translateZ" | "scaleX" | "scaleY" | "scaleZ" | "translate";
```