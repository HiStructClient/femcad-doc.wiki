## Dragging info reference

```ts
/// this is draggingInfo object shape >>>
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