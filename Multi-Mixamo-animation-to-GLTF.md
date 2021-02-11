Voici la procédure pour rassembler plusieurs animations du site [Mixamo](https://www.mixamo.com/) en un fichier GLTF.

Etape 1 :  
Télécharger au format .Fbx toutes les animations souhaitées, ou directement un "pack". Nous allons faire le cas du pack ici.  

Etape 2 :  
Faire un nouveau projet dans Blender (>2.8).  
Importer le premier .Fbx ( celui sans animation dans le cas du pack, car c'est le seul avec le model).  
Des que l'objet est chargé, il est minuscule ! Dans la fenêtre size, avec le squelette et le model sélectionné, remettre le scale à 1.  
![scale](https://raw.githubusercontent.com/Snouf-ID/WikiCPP/master/1.png)  
Faire de même pour toutes les autres animations en ouvrant les autres .Fbx.  

Etape 3 :  
Commencer par supprimer toutes les armatures et model 3D, afin qu'il ne reste qu'un model et une armature ( par exp ceux du model par défaut en bind_pose).  
Ouvrir la fenêtre d'action ( et accessoirement la fenêtre NLA track pour une meilleure compréhension)  
![action](https://raw.githubusercontent.com/Snouf-ID/WikiCPP/master/2.png)  
![action_2](https://raw.githubusercontent.com/Snouf-ID/WikiCPP/master/3.png)  
Sélectionner l'animation voulue, cliquer sur "Stash". L'animation sera prête pour l'exportation.  
![action_voulue](https://raw.githubusercontent.com/Snouf-ID/WikiCPP/master/4.png)  
![stash](https://raw.githubusercontent.com/Snouf-ID/WikiCPP/master/5.png)  
Faite de même avec les autres animations.  

Etape 4 :  
Renommer vos animations si besoin.  
![rename](https://raw.githubusercontent.com/Snouf-ID/WikiCPP/master/6.png)  
Exporter en prenant garde que NLA Track soit bien activé, normalement actif par défaut.  
![export](https://raw.githubusercontent.com/Snouf-ID/WikiCPP/master/7.png)  