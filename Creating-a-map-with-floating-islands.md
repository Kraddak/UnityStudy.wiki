A small disclaimer, random map generation was a concept never faced before. Therefore much of the contents of this section is really a study of the tutorial made by Sebastian League, and a very excellent one in my opinion. In this section I want to discuss how I built upon this generator, for creating a map of "islands" surrounded by the "void", with also ravines here and there. A possible mechanic here is to have units be pushed or pulled on ravines and fall to their doom.

## Creating a height map with Perlin noise
We can populate a 2x2 array with height values with the [Perlin noise function](https://github.com/Kraddak/UnityStudy/blob/489ba185ce781e6a0a1d597b2bd6122c70f7da07/TurnSystem/MapGeneration/Noise.cs#L9). We can also use the falloff generator to create terrain that is on the center, and have the borders "voided". We can visualize it then with black and white, having the black cells with low values, and grey and white cells with higher values.
![NoiseMap](https://github.com/Kraddak/UnityStudy/assets/40320975/343f7516-d025-4f68-8989-954155ffcdb7)

## Visualizing the map with a mesh
The next step would be to use a mesh, and use this relation: We have x and z as indexes for the matrix, and we could call the value contained in [x,z] as y, which is the height in position [x,z]. And therefore:
 a vertex is [a, b, c].
 a = x
 c = z
 b = heightMap[x,z] (aka "y")
Of course the mesh's triangle needs also to be defined, and is not that simple, but you can see [the code here](https://github.com/Kraddak/UnityStudy/blob/489ba185ce781e6a0a1d597b2bd6122c70f7da07/TurnSystem/MapGeneration/MeshGenerator.cs#L43). The parameter voidHeight is used for limiting where to create the "terrain", as I said, my objective is to have floating islands. The result is nice, but not satisfactory, as we have weird triangle like slices all over the border.
![image](https://github.com/Kraddak/UnityStudy/assets/40320975/7c4a6aae-2951-4430-9218-bd866dc75f80)







![image](https://github.com/Kraddak/UnityStudy/assets/40320975/ed305fe8-3750-4879-a973-0c193f313a8c)

![image](https://github.com/Kraddak/UnityStudy/assets/40320975/ef2c1b99-824e-4226-b4b9-f6771943015d)

![image](https://github.com/Kraddak/UnityStudy/assets/40320975/a3d1baf5-43d1-4410-9db8-3aad1cbb7b5a)

![image](https://github.com/Kraddak/UnityStudy/assets/40320975/1694d984-e246-42b0-9ea1-44bdd13f4452)
