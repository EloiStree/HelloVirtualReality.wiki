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


