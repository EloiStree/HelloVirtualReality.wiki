
# Que faison-nous cette semaine
## Punching to the break
### Objectifs 
Apprendre à gérer les mains, le corps et la tête d'un joueur en VR d'un manière ludique et surtout exutoire ;)

- [Mecanim with Hands](#)
- [Utiliser la class Physics](https://docs.unity3d.com/ScriptReference/Physics.html)
- [Inverse Kinematics](#)
  - [Kyle](https://assetstore.unity.com/packages/3d/characters/robots/space-robot-kyle-4696) 
  - [Final IK](https://assetstore.unity.com/packages/tools/animation/final-ik-14290)
  - [Echo Arena](https://youtu.be/13osPjInXUw)

# Day 3
- Merge Cube VR
- Virutal reality & Augmented reality merge with Vuforia
- Finish the two game of the fire truck jam
- Publish the basketball game of Stephane


# Day 2
## Objectifs:
- Rotation
   - [Matrix](https://www.youtube.com/watch?v=RqZH-7hlI48)
   - [Euler & Gimbal Lock](https://www.youtube.com/watch?v=zc8b2Jo7mno)
   - [Quaternion](https://www.youtube.com/watch?v=3BR8tK-LuB0)
- Quaternion Utility
   - [Quaternion.identify](https://docs.unity3d.com/ScriptReference/Quaternion-identity.html)
   - [Euler()](https://docs.unity3d.com/ScriptReference/Quaternion.Euler.html)
   - [Angle()](https://docs.unity3d.com/ScriptReference/Quaternion.Angle.html)
   - [Dot()](https://docs.unity3d.com/ScriptReference/Quaternion.Dot.html)
   - [FromToRotation()](https://docs.unity3d.com/ScriptReference/Quaternion.FromToRotation.html)
   - [Lerp()](https://docs.unity3d.com/ScriptReference/Quaternion.Lerp.html)
   - [Inverse()](https://docs.unity3d.com/ScriptReference/Quaternion.Inverse.html)
   - [LookRotation()](https://docs.unity3d.com/ScriptReference/Quaternion.LookRotation.html)
- Classic
  - Transform.Rotate()
  - Transform.forward
  - [Quaternion * DirectionVector](https://answers.unity.com/questions/186252/multiply-quaternion-by-vector.html) 
- Transform Utility
  - [Transform.LookAt](https://docs.unity3d.com/ScriptReference/Transform.LookAt.html)
  - [TransfomrPoint](https://docs.unity3d.com/ScriptReference/Transform.TransformPoint.html)
  - [Transform.InverseTransformDirection](https://docs.unity3d.com/ScriptReference/Transform.InverseTransformDirection.html)
  - [Transform.InverseTransformPoint](https://docs.unity3d.com/ScriptReference/Transform.InverseTransformPoint.html) 
- Quaternion != Commutatif
- Cross product [Wiki](https://fr.wikipedia.org/wiki/Produit_vectoriel) [Unity](https://docs.unity3d.com/ScriptReference/Vector3.Cross.html)
- Dot product [Wiki](https://en.wikipedia.org/wiki/Dot_product) [Unity](https://docs.unity3d.com/ScriptReference/Vector3.Dot.html)

### Need
- Tool to draw point positions throw time
- Tool to draw rotation Cartesian coordinate system 
- Gizmo
- Script from rotation A to rotation B

### Added
- Vector3.ProjectOnPlane()


### Question
- After work: Blender ?


# Day 1
## Objectifs:
### Jouer avec les détections physiques
- [Physics.RayCast()](https://docs.unity3d.com/ScriptReference/Physics.Raycast.html)
- [Physics.RayCastAll()](https://docs.unity3d.com/ScriptReference/Physics.RaycastAll.html)
- [Physics.SphereCast()](https://docs.unity3d.com/ScriptReference/Physics.SphereCast.html)
- [Physics.BoxCast()](https://docs.unity3d.com/ScriptReference/Physics.BoxCast.html) 
- [GraphicsRaycaster](https://docs.unity3d.com/ScriptReference/UI.GraphicRaycaster.Raycast.html)
- [Physics.OverlapSphere()](https://docs.unity3d.com/ScriptReference/Physics.OverlapSphere.html)
- [LayerMask](https://docs.unity3d.com/ScriptReference/LayerMask.html)
- [IgnoreCollision](https://docs.unity3d.com/ScriptReference/Physics.IgnoreCollision.html) & [Layer](https://docs.unity3d.com/Manual/Layers.html) 
### Utiliser les coroutines
- [Invoke](https://docs.unity3d.com/ScriptReference/MonoBehaviour.Invoke.html) [InvokeRepeat](https://docs.unity3d.com/ScriptReference/MonoBehaviour.InvokeRepeating.html)
- /!\ [BoardcastMessage](https://docs.unity3d.com/ScriptReference/Component.BroadcastMessage.html)
- [Coroutines](https://docs.unity3d.com/Manual/Coroutines.html) & [IEnumator Start()](https://docs.unity3d.com/Manual/Coroutines.html)
- [Thread](https://forum.unity.com/threads/threads-example.135578/)

### Exemple
https://github.com/JamsCenter/2017_04_03_PunchingToTheBreak




------------------------------------

# Que faisons-nous aujourd'hui
### Objectifs
![](http://cdn-static.denofgeek.com/sites/denofgeek/files/3/79//25_scorched_earth.jpg)        
Exemple: [Artery Battle VR](https://gitlab.com/JamsCenter/2018_01_23_ArteryBattleVR)      
Manuals: [NetworkTransform](https://docs.unity3d.com/Manual/class-NetworkTransform.html)- [Shoot Bullet in UNet](https://unity3d.com/fr/learn/tutorials/topics/multiplayer-networking/adding-multiplayer-shooting) - [Network.Spawning()](https://docs.unity3d.com/ScriptReference/Networking.NetworkServer.Spawn.html)
      
- [NetworkManager](https://docs.unity3d.com/ScriptReference/Networking.NetworkManager.html) , [NetworkManagerHUD](https://docs.unity3d.com/ScriptReference/Networking.NetworkManagerHUD.html), [NetworkIdentity](https://docs.unity3d.com/ScriptReference/Networking.NetworkIdentity.html)
- [SyncVar](https://docs.unity3d.com/ScriptReference/Networking.SyncVarAttribute.html), [hook](https://unity3d.com/fr/learn/tutorials/topics/multiplayer-networking/networking-player-health)
- [UNet Action](https://docs.unity3d.com/Manual/UNetActions.html)
  - [ClientRPC](https://docs.unity3d.com/ScriptReference/Networking.ClientRpcAttribute.html), [Command](https://docs.unity3d.com/ScriptReference/Networking.CommandAttribute.html)
  - [isServer](https://docs.unity3d.com/ScriptReference/Network-isServer.html), [isLocalPlayer](https://docs.unity3d.com/ScriptReference/Networking.NetworkBehaviour-isLocalPlayer.html)
- [Lobby Scene](https://youtu.be/jklWlm5v21k)



## Exemple
[![](https://docs.unity3d.com/uploads/Main/UNetDirections.jpg)](https://docs.unity3d.com/Manual/UNetActions.html)
Doc: [Manual](https://docs.unity3d.com/Manual/UNet.html) 
[Text Tutorial](https://unity3d.com/fr/learn/tutorials/s/multiplayer-networking)
[Google](https://www.google.be/search?ei=2rFnWvfoJ8r8UvzmhvAJ&q=unet+tutorial+video&oq=unet+tutorial+vi&gs_l=psy-ab.3.0.33i21k1l2.3022.4598.0.5987.12.12.0.0.0.0.163.1448.2j9.11.0....0...1c.1.64.psy-ab..1.11.1446...0j0i67k1j0i10k1j0i20i263k1j0i22i30k1.0.s5AHurcNGvU)


[SyncVar]       
public int syncVar; //Change on server, change everywhere        

[SyncVar (hook:"OnVarChange")]        
public int syncVar; //Change on server, change everywhere       
public void OnVarChange(int newVar){/*Methode executed at any network change of the var*/}       

[ClientRpc]          
public void RpcMethodeName(){/*Excuted on client from server*/}      

[Command]      
void CmdFire() {/*Excuted on client from client*/}      

NetworkServer.Spawn(bullet); // Spawn a prefab defined for network at start     


# Exercice
- Créez un scène Unity en vue FPS avec UNET (Un simple modèle qui bouge)
  - [NetworkManager](https://docs.unity3d.com/ScriptReference/Networking.NetworkManager.html)
  - [NetworkManagerHUD](https://docs.unity3d.com/ScriptReference/Networking.NetworkManagerHUD.html)
  - [NetworkIdentity](https://docs.unity3d.com/ScriptReference/Networking.NetworkIdentity.html)
- Ajouter un cube qui instancie des balles. Attacher le cube à la caméra du joueur
  - [Shoot Bullet in UNet](https://unity3d.com/fr/learn/tutorials/topics/multiplayer-networking/adding-multiplayer-shooting)
- Créer un script qui reconnait si vous êtes sur Oculus, Gear VR ou sans casque
  - Créer un comportement de déplacement différent en fonction du casque
- créer un script qui synchronise la position de la main du joueurs à travers le réseaux
- Créer un scène de [Lobby](https://youtu.be/jklWlm5v21k) pour jouer à travers le web





# To Do
Ask for a Oculus Go to make an application with it:
[https://developer.oculus.com/oculus-start/](https://developer.oculus.com/oculus-start/)


