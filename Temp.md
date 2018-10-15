# Previous Unity Workshop
- [Clean Code](https://github.com/JamsCenter/2017_10_16_UnityStarterPack/wiki/TF%23008)
- [Visual Code Tips & Tricks](https://github.com/JamsCenter/2017_10_16_UnityStarterPack/wiki/TF%23021)
- [Snippet](https://www.youtube.com/watch?v=tGmXlUFMTpk&feature=youtu.be)
# TDD ?
_À quoi sert un testeur?_
_Testeur... Gamer ou developer ?_
- [IDD: Test Drive Development](https://en.wikipedia.org/wiki/Test-driven_development)
- Piano TV: Play Identify Amplify Notify obsonlay Test & Verify
- [Selenium](https://www.seleniumhq.org/) / [Cucumber](https://cucumber.io/blog/2017/05/15/intro-to-bdd-and-tdd)
- [Mantis](https://www.mantisbt.org/) / [Issues Tracker](https://github.com/JamsCenter/2017_06_15_HelloVirtualReality/issues)

# For your own good
[![5 Dev Mistakes](http://img.youtube.com/vi/DbySIjG_wgg/maxresdefault.jpg)](https://youtu.be/DbySIjG_wgg)
1. [1:05](https://www.youtube.com/watch?v=DbySIjG_wgg&t=65s): Tried to build his own game engine for his game as a beginner       
2. [2:53](https://www.youtube.com/watch?v=DbySIjG_wgg&t=173s): Started on a game that was too big (scope is to big)   
3. [4:45](https://www.youtube.com/watch?v=DbySIjG_wgg&t=285s): Didn't show anybody his game       
4. [8:04](https://www.youtube.com/watch?v=DbySIjG_wgg&t=484s): Tried to please everybody with his game       
5. [11:07](https://www.youtube.com/watch?v=DbySIjG_wgg&t=667s): Got stuck in perfectionism﻿     
*[67 Tips for developer](http://gdu.io/insiders?ref=yt)([PDF](http://gdu.io/downloads/67-tips-for-game-developers.pdf))*      


# Debug 
- Debug.Log()
- Debug.LogWarning()
- Debug.LogError()
- Debug.Break()
- Debug.Draw()
- Profiler
- Mobile Profiler
- Break Point


# Be a hammer not a swissknife
Do one thing well | Not everything user could do
-|-
![Hammer](https://s.s-bol.com/imgbase0/imagebase3/large/FC/8/3/2/5/9200000020705238.jpg) | ![Swissknife](https://s.s-bol.com/imgbase0/imagebase3/large/FC/7/5/8/4/9200000002924857.jpg)

-------------------------------------------
## Day 1-2
_Un artiste crée ses propres outils_              
[![](https://static.boredpanda.com/blog/wp-content/uploads/2017/01/spray-paint-art-planets-leaf-skech-fb.png)](https://youtu.be/kp_vi1vFW6s?t=547)
[Outils d'artiste](http://e-cours-arts-plastiques.com/les-etonnants-outils-et-machines-des-artistes/) - [Painting Pattern](https://youtu.be/gHT1d4Esoxg?t=585) - [Spray Painting](https://youtu.be/kp_vi1vFW6s?t=547)

Cours: [Edition interface](https://github.com/JamsCenter/2017_10_16_UnityStarterPack/wiki/TF%23014) ([Eloi example](https://github.com/JamsCenter/2017_12_16_EditorExploration))
# Junior
- Créez un class Life réutilisable représentant les vies d'un personnage de jeu
  - ~~[Encapsulation](https://www.tutorialspoint.com/java/java_encapsulation.htm) xor [Propriété]~~(https://www.tutorialspoint.com/csharp_online_training/c_properties.asp)
  - ~~[Attribut](https://github.com/JamsCenter/2017_10_16_UnityStarterPack/wiki/TF%23014#attributes)~~
  - ~~[Enumeration](https://github.com/JamsCenter/2017_10_16_UnityStarterPack/wiki/TF%23014#enumeration)~~
  - ~~[MonoBehaviour Editor](https://github.com/JamsCenter/2017_10_16_UnityStarterPack/wiki/TF%23014#monobehaviour-editor) / OnValiate()~~
  - ~~[UnityEvent](https://github.com/JamsCenter/2017_10_16_UnityStarterPack/wiki/TF%23014#unityevent)~~ / [Delegate](https://openclassrooms.com/forum/sujet/qui-peut-me-clarifier-les-delegues)
  - ~~[Serializable](https://github.com/JamsCenter/2017_10_16_UnityStarterPack/wiki/TF%23014#systemserializable)~~
  - ~~[Inspector Editor](https://github.com/JamsCenter/2017_10_16_UnityStarterPack/wiki/TF%23014#inspector-edition)~~
  - [Clean Code](https://github.com/JamsCenter/2017_10_16_UnityStarterPack/wiki/TF%23008#clean-code)
  - [UnityPackage](https://docs.unity3d.com/Manual/AssetPackages.html)
  - Créer un Toolbox personnel sous Git
- Créez un fenêtre dans l'éditeur Unity permettant de voir les êtres vivant dans la scène.
  - ~~[Lancez une fenêtre depuis un menu](https://github.com/JamsCenter/2017_10_16_UnityStarterPack/wiki/TF%23014#menu-edition)~~
  - ~~[Créez une fenêtre](https://github.com/JamsCenter/2017_10_16_UnityStarterPack/wiki/TF%23014#window-edition)~~
  - ~~[Affichez des informations](https://github.com/JamsCenter/2017_10_16_UnityStarterPack/wiki/TF%23014#window-edition-option)~~
  - Trier les êtres vivants par Joueur, Neutre, Allier, Ennemi
- ~~[Créez un snippet pour visual](https://github.com/JamsCenter/2017_10_16_UnityStarterPack/wiki/TF%23021#snippet)~~
- [Soumettre un code sur l'asset store](https://github.com/JamsCenter/2017_10_16_UnityStarterPack/wiki/TF%23025#asset-store)

# Expert Challenge
- Créez un interface C# d'utilisation pour la class vie avant de commencer.
- Créez un Facade permettant de trier les êtres vivant par nombre de vie, Proximité du joueur, Difficulté (Boss, Tank, Assassin, Egal, minimon ...) (Voir [LinQ](https://github.com/JamsCenter/2017_10_16_UnityStarterPack/wiki/TF%23007#linq))
- Créer une option Focus permettant à la caméra de l'éditeur de focaliser l'être vivant sélectionné.
- Afficher les vies des éléments en jeu par dessus la fenêtre de l'éditeur
