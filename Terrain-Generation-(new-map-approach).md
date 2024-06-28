#Terrain Generation
In this section I am going to talk about a different way of generating a map using the "[terrain](https://docs.unity3d.com/Manual/script-Terrain.html)" class of unity. 
This approach differs from using a [custom mesh](https://github.com/Kraddak/UnityStudy/wiki/Creating-a-map-with-floating-islands), by using the unity terrain a lot of groundwork is already prepared for us.
My objective is to create an infrastructure that allows me to generate maps quickly and efficently, and later use it to generate scenarios randomically.
![terrain](https://github.com/Kraddak/UnityStudy/assets/40320975/a5843eda-8a28-4e5d-9bb0-4fd9f825040c)

## A cell approach
A cell C can be of different types, consider the following notation: C ∈ {F, V, O, A, W, D, S}

F = a flat floor cell

![floorF](https://github.com/Kraddak/UnityStudy/assets/40320975/50433d10-5032-4ef4-a87a-84773bf6075e)


V = a pit (hole) cell

![pitV](https://github.com/Kraddak/UnityStudy/assets/40320975/f8c02f7d-cd9d-4987-b4c4-65da15f5cb7c)


S = a slope cell climbing ↓

![slopS](https://github.com/Kraddak/UnityStudy/assets/40320975/7f03db5a-d632-44aa-821c-a123e0ef6b24)


D = a slope cell climbing →

![slopeD](https://github.com/Kraddak/UnityStudy/assets/40320975/7a73bea6-004b-4f12-abb3-98512bbeaa06)


W = a slope cell climbing ↑

![slopeW](https://github.com/Kraddak/UnityStudy/assets/40320975/f354f81f-0ba6-48cb-853d-28489bef55a8)


A = a slope cell climbing ←

![slopeA](https://github.com/Kraddak/UnityStudy/assets/40320975/e726e3c9-19a0-45ca-aaee-1cdd7111b426)


O = a obstacle of spikes

![obstacleO](https://github.com/Kraddak/UnityStudy/assets/40320975/76e1337c-5227-4fbf-9a77-bcf7ae8960d3)


Let's expand the notation putting a number (call it X) on the side of the type of cell, CX. The number X ∈ [0, max altitude] represent the altitude of the cell. So if C = F, and X = 1, we could say then that "F1" is the cell flat floor at altitude 1.
In the following example we have a matrix that represent a possible terrain of all flat cells, with only a central cell that stands on higher grounds.
```
F0 F0 F0 F0 F0
F0 F0 F0 F0 F0
F0 F0 F1 F0 F0
F0 F0 F0 F0 F0
F0 F0 F0 F0 F0
```
This example matrix would then be visualized in reality like the following image
![cellFloor](https://github.com/Kraddak/UnityStudy/assets/40320975/c4abd23e-5b23-4a21-a73a-f9ab2f010bbf)


## The [Cell](https://github.com/Kraddak/UnityStudy/blob/34e71d204eef3c9d596bfd240e7bf40f0229710e/Cells/Cell.cs#L8) class
I defined a cell class which will be later used to record if a character is on this cell or not. A collection of these cells would then represent a field of possible positions that a character could move or not move into. I divided each type of cells with inheritance from this class, and built a [method](https://github.com/Kraddak/UnityStudy/blob/34e71d204eef3c9d596bfd240e7bf40f0229710e/Cells/Cell.cs#L98) to create a cell from string using the previous notation CX.

F [cell](https://github.com/Kraddak/UnityStudy/blob/34e71d204eef3c9d596bfd240e7bf40f0229710e/Cells/WalkableCells/CellFloor.cs#L7)

S [cell](https://github.com/Kraddak/UnityStudy/blob/34e71d204eef3c9d596bfd240e7bf40f0229710e/Cells/WalkableCells/CellSlope.cs#L7)

O [cell](https://github.com/Kraddak/UnityStudy/blob/34e71d204eef3c9d596bfd240e7bf40f0229710e/Cells/UnwalkableCells/CellObstacle.cs#L8)

V [cell](https://github.com/Kraddak/UnityStudy/blob/34e71d204eef3c9d596bfd240e7bf40f0229710e/Cells/UnwalkableCells/CellVoid.cs#L7)

The important aspect to remember about the cells is that, given a cell, you should always be able to ask where the cell is in the Unity world ([Real world](https://github.com/Kraddak/UnityStudy/blob/34e71d204eef3c9d596bfd240e7bf40f0229710e/Cells/Cell.cs#L14)), and where it is in the [matrix/grid](https://github.com/Kraddak/UnityStudy/blob/34e71d204eef3c9d596bfd240e7bf40f0229710e/Cells/Cell.cs#L15) world.

## [Terrain controller](https://github.com/Kraddak/UnityStudy/blob/34e71d204eef3c9d596bfd240e7bf40f0229710e/TerrainController.cs#L10)
As an esthetic choice I decided to not use the whole map, and leave a small border between where the map actually starts (RED), and where the terrain actually starts. The terrain is also very high on purpose, again an esthetic choice. Eventually I will create a shader that will make invisible the lower part of the map, and only show the upper "real parts" of the terrain. We could say that half of the terrain is actually invisible to the user (BLUE).
![side](https://github.com/Kraddak/UnityStudy/assets/40320975/bb94d0b8-652b-44d6-981d-7303cfaa848f)
![hidden](https://github.com/Kraddak/UnityStudy/assets/40320975/0f92e5e3-e6cd-4336-9904-855e1af1c805)

Once the shaders will be in place the map would appear very different than what is in reality. The shader is out of the scope of the current objective, and therefore we are going to ignore it for now.

To understand how the Terrain controller class work, we need to understand that the unity terrain has an options to control directly the height values.
```C#
private float[,] mesh;
terrainResolution = terrain.terrainData.heightmapResolution;
mesh = new float[terrainResolution, terrainResolution];
terrain.terrainData.SetHeights(0, 0, mesh); // assigning the height values directly
```
Let's now take an arbitrary area of space, like a square 5x5 or 6x6, and say that is a cell.
![cellFloor](https://github.com/Kraddak/UnityStudy/assets/40320975/169f7a16-15ec-4447-a24d-3b4b5946c491)



It would be nice to be able to set a cell to the wanted height and to the wanted form (slope, obstacle, etc...). This is what the method [SetCell](https://github.com/Kraddak/UnityStudy/blob/34e71d204eef3c9d596bfd240e7bf40f0229710e/TerrainController.cs#L162) is doing. By giving a "curve" function in the parameters, we can decide the cell height and how it will look like (This is how I can make obstacle and slope cells).
So basically by doing "SetCell(2, 2, (_,_) => 1)", we are basically saying "Make the cell [2,2], and every point of the cell will have altitude 1" (a flat cell).

In the alias function [SetCell](https://github.com/Kraddak/UnityStudy/blob/34e71d204eef3c9d596bfd240e7bf40f0229710e/TerrainController.cs#L225), when an instance of Cell is passed, the cell itself will give the lambda function that will describe how the cell will look like, and it's altitude.

The last important step to consider is how we give the Cell class the coordinate of it's real position in the scenario. This is what the [SetCoorWorld](https://github.com/Kraddak/UnityStudy/blob/34e71d204eef3c9d596bfd240e7bf40f0229710e/TerrainController.cs#L228) function does. The method [GetPosition](https://github.com/Kraddak/UnityStudy/blob/34e71d204eef3c9d596bfd240e7bf40f0229710e/TerrainController.cs#L247) calculates the coordinates Vector3 of the four edges of the square cell. By calculating the four points, we can establish the real coordinates of the [center](https://github.com/Kraddak/UnityStudy/blob/34e71d204eef3c9d596bfd240e7bf40f0229710e/Cells/Cell.cs#L45) of the cell. 



