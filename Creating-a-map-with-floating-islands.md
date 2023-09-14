A small disclaimer, random map generation was a concept never faced before. Therefore much of the contents of this section is really a study of the tutorial made by Sebastian League, and a very excellent one in my opinion. In this section I want to discuss how I built upon this generator, for creating a map of "islands" surrounded by the "void", with also ravines here and there. A possible mechanic here is to have units be pushed or pulled on ravines and fall to their doom.

## Creating a height map with Perlin noise
We can populate a 2x2 array with height values with the [Perlin noise function](https://github.com/Kraddak/UnityStudy/blob/489ba185ce781e6a0a1d597b2bd6122c70f7da07/TurnSystem/MapGeneration/Noise.cs#L9). We can also use the falloff generator to create terrain that is on the center, and have the borders "voided". We can visualize it then wit black and white, having the black cells with low values, and grey and white cells with higher values.
![image](https://github.com/Kraddak/UnityStudy/assets/40320975/455c5b81-6d7e-4b94-ac4c-1b54817a2a42)



![image](https://github.com/Kraddak/UnityStudy/assets/40320975/7c4a6aae-2951-4430-9218-bd866dc75f80)

![NoiseMap](https://github.com/Kraddak/UnityStudy/assets/40320975/343f7516-d025-4f68-8989-954155ffcdb7)


