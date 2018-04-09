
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

