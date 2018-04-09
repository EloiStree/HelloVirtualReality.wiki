# Que faisons-nous aujourd'hui


## Day 3
### Objectifs
![](http://cdn-static.denofgeek.com/sites/denofgeek/files/3/79//25_scorched_earth.jpg)
[NetworkTransform](https://docs.unity3d.com/Manual/class-NetworkTransform.html)- [shoot in UNet](https://unity3d.com/fr/learn/tutorials/topics/multiplayer-networking/adding-multiplayer-shooting) - [Network.Spawning()](https://docs.unity3d.com/ScriptReference/Networking.NetworkServer.Spawn.html)

## Day 2
### Objectifs
![](https://wallpaperscraft.com/image/boy_goku_genkidama_brunette_muscles_moon_force_23018_1280x960.jpg)
Cours: [Network](https://github.com/JamsCenter/2017_10_16_UnityStarterPack/wiki/TF%23026)     
Challenge: Goku Challenge        
Demo: [Simple Button Example](https://github.com/JamsCenter/2017_01_23_SimpleButtonGame)       
- [NetworkManager](https://docs.unity3d.com/ScriptReference/Networking.NetworkManager.html) , [NetworkManagerHUD](https://docs.unity3d.com/ScriptReference/Networking.NetworkManagerHUD.html), [NetworkIdentity](https://docs.unity3d.com/ScriptReference/Networking.NetworkIdentity.html)
- [SyncVar](https://docs.unity3d.com/ScriptReference/Networking.SyncVarAttribute.html), [hook](https://unity3d.com/fr/learn/tutorials/topics/multiplayer-networking/networking-player-health)
- [UNet Action](https://docs.unity3d.com/Manual/UNetActions.html)
  - [ClientRPC](https://docs.unity3d.com/ScriptReference/Networking.ClientRpcAttribute.html), [Command](https://docs.unity3d.com/ScriptReference/Networking.CommandAttribute.html)
  - [isServer](https://docs.unity3d.com/ScriptReference/Network-isServer.html), [isLocalPlayer](https://docs.unity3d.com/ScriptReference/Networking.NetworkBehaviour-isLocalPlayer.html)



## To know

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

 