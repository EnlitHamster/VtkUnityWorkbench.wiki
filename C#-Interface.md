The C# interface of the plugin in Unity is made of a main static class that contains all the ordinary operations you may need for using the plugin, and a number of helper classes and structs all defined in the `VtkUnityWorkbench` namespace.

## VtkUnityWorkbenchPlugin

Starting from the file `VtkUnityWorkbenchFunctions.cs`, this presents the `VtkUnityWorkbenchPlugin` static class containing the main plugin interface. This enables to 

- Get the properties of a vtk object
- Set the properties of a vtk object
- Register the UI object for a particular vtk component
- Show the UI for a component
- Destroy the UI for a component

### `GetProperty`

#### Signature

`public static T GetProperty<T>(int shapeId, string propertyName) where T : IConvertible`

T is the type of the value to be returned, which can either be a native value from C# or a custom struct/class/type defined by you implementing the `IVtkStringConvertible` and for which you provide a `TypeConverter` (See `Double3` for reference)

#### Parameters

- `shapeId`: the id of the vtk object as given from the `VtkToUnity` plugin when adding the object to the scene.
- `propertyName`: the name of the property as reported in the [VTK wiki](https://vtk.org/doc/release/5.4/html/classes.html).

#### Example usage

```Csharp
VtkToUnityPlugin.Float4 colour = new VtkToUnityPlugin.Float4();
colour.SetXYZW(0.0f, 0.0f, 1.0f, 1.0f);

int coneId = VtkToUnityPlugin.AddShapePrimitive(
    2,      // id of the cone in the VtkToUnity plugin
    colour, // Color of the cone represented as a 4D vector
    0.5f    // Scale of the cone in the Unity scene
);

// Retrieves the height of the cone from VTK
double height = VtkUnityWorkbenchPlugin.GetProperty<double>(id, "Height");

// Prints in the Debug console the cone id and height
Debug.Log("The cone {0} has height {1}", coneId, height);
```

Output: `The cone 0 has height 0.5`

### `SetProperty`

#### Signature

`public static void SetProperty<T>(int shapeId, string propertyName, T newValue) where T : IConvertible`

T is the type of the value to be returned, which can either be a native value from C# or a custom struct/class/type defined by you implementing the `IVtkStringConvertible` and for which you provide a `TypeConverter` (See `Double3` for reference)

#### Parameters

- `shapeId`: the id of the vtk object as given from the `VtkToUnity` plugin when adding the object to the scene.
- `propertyName`: the name of the property as reported in the [VTK wiki](https://vtk.org/doc/release/5.4/html/classes.html).
- `newValue`: the new value the property will take.

#### Example usage

```Csharp
VtkToUnityPlugin.Float4 colour = new VtkToUnityPlugin.Float4();
colour.SetXYZW(0.0f, 0.0f, 1.0f, 1.0f);

int coneId = VtkToUnityPlugin.AddShapePrimitive(
    2,      // id of the cone in the VtkToUnity plugin
    colour, // Color of the cone represented as a 4D vector
    0.5f    // Scale of the cone in the Unity scene
);

// Sets the resolution of the cone from VTK
VtkUnityWorkbenchPlugin.SetProperty<int>(id, "Resolution", 50);
```

### `RegisterComponentFactory`

#### Signature

`public static void RegisterComponentFactory(string callbackComponent, IComponentFactory factory)`

#### Parameters

- `callbackComponent`: the id of the vkt component for which the UI is created. Should be based on the name of the component itself (e.g. `vtkConeSource`) and, if it is specific for a single attribute, that attribute (e.g. `vtkConeSource.Height`). It may also be just a type (e.g. `double`) and it can specify filter criteria to append (e.g. `double:range` for a range input, `int:magnitude` for order of magnitude input, `vtkConeSource:noAngle` for input UI for all attributes of vtkConeSource except for the angle).
- `factory`: implementation of `IComponentFactory` which is used to show or hide the UI when needed.

#### Example usage

```Csharp
private class VtkConeSourceUIFactory : IComponentFactory
{
    public void Show() { /* TODO: show UI */ }
    public void Destroy() { /* TODO: hide UI */ }
}

// ...

// Instantiate the factory
var coneFactory = new VtkConeSourceUIFactory();
// Register the factory
VtkUnityWorkbenchPlugin.RegisterComponentFactory(
    "vtkConeSource", // The name of the vtk component the UI is made for
    factory          // Factory for the UI
);
```