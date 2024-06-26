#Terrain Generation
In this section I am going to talk about a different way of generating a map using the "[terrain](https://docs.unity3d.com/Manual/script-Terrain.html)" class of unity. 
This approach differs from using a [custom mesh](https://github.com/Kraddak/UnityStudy/wiki/Creating-a-map-with-floating-islands), by using the unity terrain a lot of groundwork is already prepared for us.

## A cell approach
Consider the following notation:
F = a flat floor cell
![floorF](https://github.com/Kraddak/UnityStudy/assets/40320975/50433d10-5032-4ef4-a87a-84773bf6075e)


V = a pit (hole) cell


S = a slope cell climbing ↓


D = a slope cell climbing →


W = a slope cell climbing ↑


A = a slope cell climbing ←


O = a obstacle of spikes




```
F0 F0 F0 F0 F0
F0 F0 F0 F0 F0
F0 F0 F1 F0 F0
F0 F0 F0 F0 F0
F0 F0 F0 F0 F0
```

I want the (terrain) to divided in square cells, and be able to map terrain cells into this [GridSystem](https://github.com/Kraddak/UnityStudy/blob/34e71d204eef3c9d596bfd240e7bf40f0229710e/GridSystem.cs#L12C9-L12C51).


In my game I want to use a square like map, with square cells. The following image contains the kind of terrain/cells I intend to use for now.
![cells](https://github.com/Kraddak/UnityStudy/assets/40320975/28c88625-7dc7-45d4-9485-df2553a70fee)



![cellFloorPoints](https://github.com/Kraddak/UnityStudy/assets/40320975/d0b0aac7-7238-4bbc-b60e-a8728d158556)
