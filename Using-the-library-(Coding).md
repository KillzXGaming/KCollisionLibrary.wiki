Namespaces:

```csharp
using KclLibrary;
using System.Numerics;
```
Loading a new KCL file and also saving it.

```csharp
KCLFile kclFile = new KCLFile("map.kcl");
kclFile.Save("savedMap.kcl");
```

Turning it into a .obj

```csharp
KCLFile kclFile = new KCLFile("map.kcl");
ObjModel obj = kclFile.CreateGenericModel();
obj.Save("map.obj");
```

Loading vertex information.

```csharp
KCLFile kclFile = new KCLFile("map.kcl");
foreach (var model in kclFile.Models) {
    foreach (var prisim in model.Prisims) {
        //Stores 3 vertex positions and a normal
        Triangle triangle = model.GetTriangle(prisim);

        Vector3 positionA = triangle.Vertices[0];
        Vector3 positionB = triangle.Vertices[1];
        Vector3 positionC = triangle.Vertices[1];
        Vector3 normal = triangle.Normal;

        //The material flag
        ushort materialAttribute = prisim.CollisionFlags;
    }
}
```
Creating a new KCL from a .obj.

```csharp
ObjModel obj = new ObjModel("map.obj");
//Customized settings for generating a collision.
//Settings can vary between games.
var settings = new CollisionImportSettings()
{
	//Octree Settings
	PaddingMax = new System.Numerics.Vector3(1, 1, 1),
	PaddingMin = new System.Numerics.Vector3(-1, -1, -1),
	MaxRootSize = 1024,
	MinRootSize = 128,
	MinCubeSize = 128,
	MaxTrianglesInCube = 50,
	//Model Settings
	PrisimThickness = 1,
};

//Turn the .obj file into triangles used to make a collision file.
//FileVersion determines the version.
//GC is Gamecube
//Wii for Wii
//DS for Nintendo DS
//3DS for Nintendo 3DS
//Version 2 for Wii U and Switch.
//The boolean configures big endian or little endian.
//Settings configure specific settings for generating the collision.

KCLFile kclFile = new KCLFile(obj.ToTriangles(), FileVersion.VersionGC, true, settings);
kclFile.Save("gamecubeCol.kcl");
```
