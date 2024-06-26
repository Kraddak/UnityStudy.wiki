#Terrain Generation
In this section I am going to talk about a different way of generating a map using the "[terrain](https://docs.unity3d.com/Manual/script-Terrain.html)" class of unity. 
This approach differs from using a [custom mesh](https://github.com/Kraddak/UnityStudy/wiki/Creating-a-map-with-floating-islands), by using the unity terrain a lot of groundwork is already prepared for us.

## A cell approach
Consider the following notation:
F = a flat floor cell
![floorF](https://github.com/Kraddak/UnityStudy/assets/40320975/38b17c69-9c22-4b6a-bbdd-0b79d10174b8)

V = a pit (hole) cell
![pitV](https://github.com/Kraddak/UnityStudy/assets/40320975/f314a96b-7b62-4625-a35a-b55c17989565)

S = a slope cell climbing ↓
![slopS](https://github.com/Kraddak/UnityStudy/assets/40320975/748a1eb4-8f3e-44c6-8033-5d79b8fb5272)

D = a slope cell climbing →
![slopeD](https://github.com/Kraddak/UnityStudy/assets/40320975/c57ea287-c3b4-41b5-b9b6-96c934512682)

W = a slope cell climbing ↑
![slopeW](https://github.com/Kraddak/UnityStudy/assets/40320975/2d28b5a7-777f-4dbd-b944-ebe59a4ba657)

A = a slope cell climbing ←
![slopeA](https://github.com/Kraddak/UnityStudy/assets/40320975/13d1e2ca-66d1-4399-87aa-b47caccbb037)

O = a obstacle of spikes
![pitV](https://github.com/Kraddak/UnityStudy/assets/40320975/99dd7a9a-268e-40bf-8aff-a31a3f3bde79)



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
