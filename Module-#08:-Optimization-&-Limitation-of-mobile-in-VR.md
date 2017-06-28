## Optimiser un scène brute pour le mobile
- Concept à pratiquer et appréhender:
	- Afficher les frames par seconde (   ) 
	- Ne pas faire confiance à l'ordinateur
	- Unity profiler par Wi-Fi(Manuel:[1](https://developer.oculus.com/blog/squeezing-performance-out-of-your-unity-gear-vr-game/) [2](https://developer.oculus.com/blog/squeezing-performance-out-of-your-unity-gear-vr-game-continued), [Blog](https://forums.oculus.com/developer/discussion/21703/how-can-i-profile-my-app-while-its-connected-to-the-gearvr))
	- Drawcall: Nombre d'objets à rendre (   ) 
	- Mesh static et l'Occlusion Culling (   ) 
	- Lowpoly: Limiter le nombre de triangles (   ) 
	- Level of Detail (LOD) (   ) 
	- Décimation de triangles ( [Blender](https://docs.blender.org/manual/ja/dev/modeling/modifiers/generate/decimate.html)  [MeshLab](http://www.meshlab.net/)  ) 
	- Lumière et ombrage (  )
	- Transparence des objets (  )
	- Les shaders et la VR
        - Vertex Color ( [Explication](https://youtu.be/HDsXbnixRgQ)  [Forum](https://forum.unity3d.com/threads/standard-shader-with-vertex-colors.316529/) [Blog](http://wiki.polycount.com/wiki/Vertex_color)   [Tutroial](https://www.youtube.com/results?search_query=vertex+color+unity&spfreload=5) )

	- La fusion des meshs.
	- Bonus: Groupe d'objets animés
	- Bonus: Le Pool Design Pattern et le Garbedge Collector



### Brouillons du cours
- https://docs.unity3d.com/Manual/MobileOptimizationPracticalGuide.html
- https://docs.unity3d.com/Manual/MobileOptimizationPracticalScriptingOptimizations.html
- https://docs.unity3d.com/Manual/OptimizingGraphicsPerformance.html

### Wi-Fi Profiler: 
- https://docs.unity3d.com/Manual/ProfilerWindow.html

## Tips and Tricks

Draw big, opaque meshes last
Dynamically change your CPU / GPU throttling settings
Update render targets infrequently
Lower the target eye resolution
Compress your textures
Use texture atlases


## Code Tips

Cache references to GetComponent<> calls. Don’t use it in Update, save it in a variable and call it in Start.
Don’t use FindObjectbyName, Type or anything similar.
Don’t use SendMessage or BroadcastMessage
Use Generics, and don’t use LINQ. (Language Integrated Query)
Raycasts and Distance checks are super cheap. Use them liberally