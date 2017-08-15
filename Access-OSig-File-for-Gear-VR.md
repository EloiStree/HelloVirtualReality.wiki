Hello to you visitor :)     
_Bonjour à vous visiteur_

# Je suis pressé !
_Si vous n'avez pas le temps de comprendre ce qu'est un OSig file, 
Vous pouvez suivre ces étapes:_
1. Installez l'application [InstaVR]( http://goo.gl/C87WCq) :  http://goo.gl/C87WCq
2. Lancez l'application et copiez le numéro affiché.
3. Envoyez le numéro à la personne en charge qui vous l'a demandé.


# C'est quoi l'histoire derrière ?

## Un OSig quoi !?
Si vous êtes ici, c'est parce que vous aimeriez avoir accès à une application GearVR pour la réalité virtuelle qui est en développement. La personne en charge du projet a accepté mais elle vous demande maintenant votre identifiant pour générer un autorisation.

Pas de crainte c'est totalement normal.    
     
Pour faire simple, le développeur doit généré un autorisation sur le site d'Oculus:     
"Moi, Mr XY, j'authorize le téléphone avec l'identifiant xyz123456h2g2 à utiliser les outils Oculus."    
Un fichier, nommé "OSig", sera généré par le site web d'Oculus.    

Il ne reste plus qu'à ajouter ce fichier à l'application et la régénéré.    
Votre téléphone aura maintenant l'autorisation  de faire tourner l’application en développement sous Gear VR.

Vous pouvez trouver plus d'information ici:      
https://developer.oculus.com/distribute/latest/concepts/publish-mobile-app-signing/    
Ou généré vous même autorisation sur le lien suivant:   
https://dashboard.oculus.com/tools/osig-generator/   
  
### Comment puis-je avoir l'identifiant de mon téléphone ?

#### Si vous n'y connaissez rien à informatique.
1. Allez sur le lien suivant depuis votre téléphone: http://goo.gl/C87WCq
2. Installez et ouvrez l'application
3. Copiez le code afficher et envoyez le à la personne en charge du projet ;)

#### Si vous êtes bidouilleur
1. Installez le SDK Android  (0) 
2. Ajoutez au “Path” window l’outil ADB.exe 
(Installé par défaut à ce ici: C:\Users\[username]\AppData\Local\Android\sdk\platform-tools)
3. Tapez au clavier “Window+R”   
4. Ecrivez “cmd” et validez.     
5. Connectez votre téléphone    
6. Ecrivez dans l’invite de commande   
“adb devices” et validez      
7. Récupérez l’id de votre téléphone connecté.(1)

_(0) Cela peu prendre du temps ! Video = https://www.youtube.com/watch?v=oaNM-lt_aHw_    
_(1) ADB a toujours un peu de difficulté à identifier les téléphones._    
_Si votre téléphone n'est pas dans la liste, n'hésitez pas à le débrancher et le rebrancher._    


### Comment puis-je créer l'Osig file ?
Requis: _Récupérer l'identifiant de votre téléphone_

0. Créez ou connectez vous à votre compte sur https://www.oculus.com/     
1. Connectez vous à https://dashboard.oculus.com/tools/osig-generator/
2. Entrez l’identifiant du téléphone dont vous voulez générer l'autorisation.
3. Téléchargez l'Osig file généré.
4. Envoyez le fichier au développeur en charge du projet ;)
  
### Je suis le développeur... Que dois-je faire ?
Si vous êtes développeur d'une application Unity3D.         
Il vous suffit de placer ce fichier dans le dossier suivant        
Project/Assets/Plugins/Android/assets/       
Ensuite de recompiler l'application ;)    

PS: Si vous ne voulez pas recompiler, je vous invite à lire le lien suivant:
https://headjack.io/tutorial/distribute-gear-vr-app-outside-oculus-store/


# Articles similaires
- https://support.eevo.com/hc/en-us/articles/219464508-How-to-Get-An-Osig-Oculus-Signature-File
- https://startvr.co/how-to-get-your-samsung-gear-vr-device-id/
- https://headjack.io/tutorial/distribute-gear-vr-app-outside-oculus-store/
## App
- Device ID: https://play.google.com/store/apps/details?id=com.evozi.deviceid&hl=en
- Sideload VR: https://play.google.com/store/apps/details?id=com.sideloadvr.market
- Insta VR: https://play.google.com/store/apps/details?id=co.instavr.instavrgearvrutil

Source de l'information:   
https://developer3.oculus.com/documentation/mobilesdk/latest/concepts/mobile-submission-sig-file/    