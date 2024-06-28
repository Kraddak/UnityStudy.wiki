#Terrain Generation
In this section I am going to talk about a different way of generating a map using the "[terrain](https://docs.unity3d.com/Manual/script-Terrain.html)" class of unity. 
This approach differs from using a [custom mesh](https://github.com/Kraddak/UnityStudy/wiki/Creating-a-map-with-floating-islands), by using the unity terrain a lot of groundwork is already prepared for us.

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


## The Cell class
I defined a [Cell](https://github.com/Kraddak/UnityStudy/blob/34e71d204eef3c9d596bfd240e7bf40f0229710e/Cells/Cell.cs#L8) class which will be later used to record if a character is on this cell or not. A collection of these cells would then represent a field of possible positions that a character could move or not move into. I divided each type of cells with inheritance from this class, and built a [method](https://github.com/Kraddak/UnityStudy/blob/34e71d204eef3c9d596bfd240e7bf40f0229710e/Cells/Cell.cs#L98) to create a cell from string using the previous notation CX.

F [cell](https://github.com/Kraddak/UnityStudy/blob/34e71d204eef3c9d596bfd240e7bf40f0229710e/Cells/WalkableCells/CellFloor.cs#L7)

S [cell](https://github.com/Kraddak/UnityStudy/blob/34e71d204eef3c9d596bfd240e7bf40f0229710e/Cells/WalkableCells/CellSlope.cs#L7)

O [cell](https://github.com/Kraddak/UnityStudy/blob/34e71d204eef3c9d596bfd240e7bf40f0229710e/Cells/UnwalkableCells/CellObstacle.cs#L8)

V [cell](https://github.com/Kraddak/UnityStudy/blob/34e71d204eef3c9d596bfd240e7bf40f0229710e/Cells/UnwalkableCells/CellVoid.cs#L7)

The important aspect to remember about the cells is that, given a cell, you should always be able to ask where the cell is in the Unity world ([Real world](https://github.com/Kraddak/UnityStudy/blob/34e71d204eef3c9d596bfd240e7bf40f0229710e/Cells/Cell.cs#L14)), and where it is in the [matrix/grid](https://github.com/Kraddak/UnityStudy/blob/34e71d204eef3c9d596bfd240e7bf40f0229710e/Cells/Cell.cs#L15) world.


I want the (terrain) to divided in square cells, and be able to map terrain cells into this [GridSystem](https://github.com/Kraddak/UnityStudy/blob/34e71d204eef3c9d596bfd240e7bf40f0229710e/GridSystem.cs#L12C9-L12C51).


In my game I want to use a square like map, with square cells. The following image contains the kind of terrain/cells I intend to use for now.
![cells](https://github.com/Kraddak/UnityStudy/assets/40320975/28c88625-7dc7-45d4-9485-df2553a70fee)



![cellFloorPoints](https://github.com/Kraddak/UnityStudy/assets/40320975/d0b0aac7-7238-4bbc-b60e-a8728d158556)
