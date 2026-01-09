Welcome to the SAM_gbXML wiki!

## Usage

**Converting gbXML to SAM**<br />
The library provides extension methods that allow you to easily convert gbXML geometry objects to SAM geometry objects. For example, to convert a gbXML opening object to a SAM aperture object, you can use the following code:

```csharp
using SAM.Analytical.gbXML;

...

var gbxmlOpening = ...; // get the gbXML opening object
var samAperture = gbxmlOpening.ToSAM();
```
**Analyzing gbXML geometry objects**<br />
The library also provides methods for analyzing gbXML geometry objects and calculating their properties. For example, to calculate the area of a gbXML polygon object, you can use the following code:

```csharp
using SAM.Geometry.gbXML;

...

var gbxmlPolygon = ...; // get the gbXML polygon object
var area = gbxmlPolygon.GetArea();
```

**Creating gbXML geometry objects**<br />
You can also create gbXML geometry objects from scratch using the classes provided in the library. For example, to create a gbXML polygon object, you can use the following code:

```csharp
using SAM.Geometry.gbXML;

...

var vertices = new List<Point3D> { new Point3D(0, 0, 0), new Point3D(1, 0, 0), new Point3D(1, 1, 0), new Point3D(0, 1, 0) };
var gbxmlPolygon = new Polygon(vertices);
```

**Validating gbXML files**<br />
The library provides methods for validating gbXML files. For example, to validate a gbXML file, you can use the following code:
```csharp
using SAM.Geometry.gbXML;

...

var gbxmlFile = ...; // get the path to the gbXML file
var errors = gbxmlFile.Validate();
```
