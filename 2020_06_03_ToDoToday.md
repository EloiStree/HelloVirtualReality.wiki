## Direct Link
- [Magic Door links](https://github.com/EloiStree/HelloVirtualReality/issues/55)
- [Optimisation](https://github.com/EloiStree/HelloVirtualReality/issues/52)
- [URP vs HDRP](https://github.com/EloiStree/HelloVirtualReality/issues/54)

à utiliser  
exercice 1  
- https://gitlab.com/eloistree/2020_05_31_kitchendemo.git
- https://gitlab.com/eloistree/2020_05_31_utensilsdemo.git

exercice 2  
- https://github.com/EloiStree/2020_05_28_MagicDoorsRoomPattern
- https://gitlab.com/eloistree/2020_05_28_JimmyScreamFPS



### Step-by-Step
- 1. Rename and clean the room project of yesterday
   - Git Name & Package clean
- 2. Ajouter son Git au [partage de groupe](https://docs.google.com/spreadsheets/d/1ix5-vepfv-0SybpaODpU39KDhYOog2d64DxLUBR03CU/edit?usp=sharing)
- 3. Import Jimmy and Magic Room Pattern in the Quarantine project



## Magic Door & Les bases de l'optimisation
Le poison se mange à petit dose 😁.

Deux sujets pour le cours d'aujourd'hui:
- Package Manager Dependencies: Suivant le cours d'hier, je vais vous apprendre à créer un dépendance entre deux packages. Pour cela, je vais vous introduire à un package que vous allez devoir utiliser pour l'atelier de la semaine prochaine.
- Optimisation: Aujourd'hui nous allons parler des bases de l'optimisations dans Unity avec l'optique de faire tourner tout vos future jeux sur une patate... communément appelé: Android 📱.

Oui, je suis vache de commencer directement après git sur un cours d'optimisation... Je suis un [Pervers narcissique](https://www.youtube.com/watch?v=7AE_O7CIJfA).
Mais il faut comprendre que lors de la création d'un jeu. Si le programmeur n'est pas trop mauvais, les causes d'un jeu avec des mauvaises performances est très très souvent lier aux graphistes.

L'optimisation est un sujet vaste et demande des semaines de pratique pour maîtriser les bases.    
Heureusement la vie est long et les échecs possibles infinis.  
Je ne compte donc pas vous apprendre ce cours en un jour.   

Mon but aujourd'hui est de vous présentez un peu les bases des techniques d'optimisations et de vous initiez à ses outils de lecture.


# Objectifs 
## Junior
- Créer un package avec une pièce 3D (fait à la main ou à partir d'assets de l'asset store)
- Ajouter à votre project de quarantaine dans le manifest:
  -  [Magic Door Pattern](https://gitlab.com/eloistree/2020_05_28_MagicDoor)
  -  [Jimmy Scream FPS](https://gitlab.com/eloistree/2020_05_28_JimmyScreamFPS) 
- Pratiquer une à deux techniques d'optimisations survolées dans le cours théorique.
  - LOD, Light Baking, Mesh baking dans Blender 
  - ... 


Pas d'idée de par où commencer sur le sujet de l'optimisation?  
Ce que je vous conseils de faire:
- Une pièce dont tout les meubles sont sur un seul atlas et un seul mesh de moins de 65.000 triangles. (Si vous partez d'assets de Unity, utilisé un ["Mesh Baker"](https://assetstore.unity.com/?q=mesh%20baker&orderBy=4))
- Y placer des objects utilisant le Level of Detail dans la pièce
- D'utiliser l'Occlusion Culling pour les objects qui ne bougent pas et qui ne font pas partie du mesh de la pièce. 
- D'utiliser le baking des lumières dans Unity ou dans Blender
- Pratiquer un style graphique low poly et sans ombrage calculé
- Dit bonjour à Jimmy
- Utiliser le profiler 😍!

## Expert 
- Faire les objectifs junior avant tout.
- Pratiquer une technique complexe d'optimisations:
  - LOD de long distance "Faux semblants"
  - Mesh Baking avec Mesh Baker
  - ...
- Analyser comment la VR réagit aux post-process avec le Profiler
- Compiler sur votre téléphone
- Explorez [Google Seurat](https://youtu.be/w0n4fuC4fNU?t=203) ([Tuto](https://www.youtube.com/watch?v=FTI_79f02Lg) - [Doc](https://developers.google.com/vr/discover/seurat))
- Explorez [Amplify Impostors](https://youtu.be/w0n4fuC4fNU?t=203) ([Buy](https://assetstore.unity.com/packages/tools/utilities/amplify-impostors-119877))

------------------

## Jimmy Screamer
https://gitlab.com/eloistree/2020_05_28_JimmyScreamFPS
[![Youtube Video](http://img.youtube.com/vi/gfkts0u-m6w/maxresdefault.jpg)](https://youtu.be/gfkts0u-m6w?t=10)
![FPS](https://camo.githubusercontent.com/0b945e8b4070764c4c221ab49aa6291b56d966af/68747470733a2f2f692e696d6775722e636f6d2f764f30704963692e676966)

