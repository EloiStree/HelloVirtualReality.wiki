# Hello Android & Play Store(s)
Dans le passé, faire une application Android demandait une demi-journée à configuré votre ordinateur.
Avec Unity Hub et Unity 2019, c'est l'histoire de deux-trois boutons. 

Comme le Magic Leap, l'Oculus Quest, les casques de réalités virtuelles chinois et beaucoup d'autres tournent sur des dérivés d'Android. Pratiquons la base.
- Créé un simple application android utilisant l'accéléromètre et/ou le gyroscope.
  - Voir [Accelerometer](https://docs.unity3d.com/ScriptReference/Input-acceleration.html) - [Gyroscope](https://docs.unity3d.com/ScriptReference/Input-gyro.html) - [Compass](https://docs.unity3d.com/ScriptReference/Input-compass.html)
- Créé une application qui écoute le touché de l'utilisateur.
  - Voir [MouseButton](https://docs.unity3d.com/ScriptReference/Input.GetMouseButton.html) - [Touch](https://docs.unity3d.com/ScriptReference/Input-touches.html)
- Utiliser le profiler en WiFi pour debugger les performances.
  - Voir [Profiler for Optimisation](https://github.com/EloiStree/HelloVirtualReality/issues/52#issuecomment-637026902)

Package:  
- [Jimmy screamer](https://gitlab.com/eloistree/2020_05_28_JimmyScreamFPS)
- [Android Stereo Diplayer](https://gitlab.com/eloistree/2020_06_08_ReadyToUseAndroidAssetDisplayer)
  - [Stereo Viewer](https://gitlab.com/eloistree/2020_06_06_StereoViewer)
  - [Android Turn Around (Accelerometer)](https://gitlab.com/eloistree/2020_06_05_AndroidTurnAroundAccelero)  

Copy-past in manifest:
```
"be.eloistree.readytouseandroidassetdisplayer":"https://gitlab.com/eloistree/2020_06_08_ReadyToUseAndroidAssetDisplayer.git",  
"be.eloistree.androidturnaroundaccelero":"https://gitlab.com/eloistree/2020_06_05_AndroidTurnAroundAccelero.git",
"be.eloistree.stereoviewer":"https://gitlab.com/eloistree/2020_06_06_StereoViewer.git",
```

### Topic
- [Android workshop archive](https://github.com/EloiStree/HelloUnity/issues/42)
- [Unlock Phone as Developer](https://github.com/EloiStree/CodeAndQuestsEveryDay/issues/377)
- [Install & Create an Android Unity Application](https://github.com/EloiStree/HelloUnity/issues/39)
- [Debug Android Application with Unity](https://github.com/EloiStree/HelloUnity/issues/40)
- [Publish Android Application with Unity](https://github.com/EloiStree/HelloUnity/issues/41)
### Archive
- [Exercice pratique Android](https://github.com/EloiStree/HelloUnity/wiki/M%237009)
- [360 Sphere for Photo App](https://sketchfab.com/3d-models/360-sphere-b9bbaac234ba4c4f8f29b3a98e4c5744)
- [Applications for Gear VR & Cardboard](https://github.com/EloiStree/HelloVirtualReality/issues/61)
  - [C'est quoi un cardboard ?](https://github.com/EloiStree/HelloVirtualReality/wiki/M%238003) ([Slides](https://docs.google.com/presentation/d/1SfjUvsefmJ9_Nxdqqun5wrcrfgWbGUAOqiBgjBWA5v8/edit?usp=sharing))
- [Set Quest Manifest](https://github.com/EloiStree/CodeAndQuestsEveryDay/issues/376)
- [Use ADB Commands](https://github.com/EloiStree/CodeAndQuestsEveryDay/wiki/AdbCommands)


## Atelier
![Jeu du labyrinthe](https://toutpourlejeu.com/10673-medium_default/jeu-labyrinthe-en-bois-22-x-21-x-55-cm-a-billes.jpg)
### Junior
Créé une scène à partir du code exemple suivant
`"be.eloistree.androidturnaroundaccelero":"https://gitlab.com/eloistree/2020_06_05_AndroidTurnAroundAccelero.git",`
qui incline un plateau possédant des billes
### Expert
Fait apparaître des billes à l'aide de vos doigts qui on des couleurs différents en fonction de l'index de doigt dans l'exercice junior (Voir [Viewport To World](https://docs.unity3d.com/ScriptReference/Camera.ViewportToWorldPoint.html) )


----------------------------------

# Short introduction to Hello Oculus API & Toolboxes
Comme vous n'avez pas de casque, cette partie du cours sera juste un survole.
Mais il est important de vous montrez à quoi ressemble la structure d'un project VR en sa globalité sous Unity.

- Oculus API
- Steam VR, Vive & WMR
- Unity XR
- VRTK
- MRTK
- Assets store

Some links:
[About VRTK](https://github.com/EloiStree/HelloVirtualReality/issues/3)  
[About Design](https://github.com/EloiStree/HelloVirtualReality/issues/57)  

-------------------------------

# Start of Day 3: Package manager for prog
Aujourd'hui on commence le projet de demain par un choix des codes à implémenter et d'un discussion sur le sujet des assets sympatiques à ajouter au projet (vs complexité/risk).

Je vais vous présenter des idées que l'ont pourrait coder dans le project (Voir [VR non VR](https://github.com/EloiStree/HelloVirtualReality/issues/62) et [Proposition d’artiste](https://github.com/EloiStree/HelloVirtualReality/issues/64)).

Le but est de finir la journée en sachant ce que tout le monde doit coder demain. 
Voir Axel, Matteo et Médéric pour les droits de veto et répartition de tâches.

Si vous présentez que vous n'arriverez pas à finir votre tâche pour demain 16-18H.  
N'hésitez pas à utiliser c'est heure supplémentaire pour revoir le package manager ou commencer l'exercice de demain. 


## Tutorial étape par étape de l'exercice de demain
[![Youtube Video](http://img.youtube.com/vi/t4G4xLq3kn8/maxresdefault.jpg)](https://github.com/EloiStree/2019_01_30_HelloUnityPackageToolbox/wiki/HelloPackage_AdvanceDevGuide) 
### Rappel
Le but de l'exercice est:
- de vous faire créer un code VR utilisable sans avoir de casque d'un un projet commun.
- de vous faire pratiquer le workflow d'un travail en équipe entre manager, intégrateur et développeurs.
- de vous faire vivre une deathline et une production

Ce qui veut dire que je demande d'essayer de faire l'exercice de la même manière que dans la vidéo si dessus.
Si vous n'arrivez pas à faire deux packages avec les dépendances ou de faire une dépendance à "Room Pattern".
**Le minimum à réussir pour vendredi est de faire un package toolbox compréhensible par les intégrateur et de l'intégré au projet principale.**

Souvenez vous que la deathline est vendredi 14h. 
_(C'est mieux d'avoir un outil simple, utile et fini sans tout le fonctionnalité "nice to have" qu'un outil complexe incorrectement codé pour une production.)_
