In the Dorian Engine, position-rotation-scale is stored in a `Transform` component.

## Technical info
Position, rotation and scale are stored in `Vector3`. They are `public` members and can be accessed by `.Position`, `.Rotation`, `.Scale`.

## Declaring a new `Transform`
Below shows several implementations for declaring a new Transform
- `new Transform(new Vector3(0, 0, 0), new Vector3(0, 0, 0), new Vector3(1, 1, 1));`. This code declares a new `Transform` and sets it's position to (0;0;0), it's rotation to (0;0;0) and scale to (1;1;1).
- `new Transform(new Vector3(0, 0, 0), new Vector3(0, 0, 0));`. This code declares a new `Transform` with it's position set to (0;0;0), rotation to (0;0;0) and uses the default scale.
- `new Transform(new Vector3(0, 0, 0);`. This code declares a new `Transform` with it's position set to (0;0;0). The rotation and scale values are set to their default values.
- `new Transform();`. This code declares a new `Transform` with default position-rotation-scale values. Best for debugging purposes