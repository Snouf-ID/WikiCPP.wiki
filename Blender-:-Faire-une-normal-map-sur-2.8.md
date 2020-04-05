Etape 1 :   
Création de deux objets ( un en basse résolution, un en haute résolution).  
Pour ce faire, dans edit mode, edge -> subdivision.  
Modifier l'objet comme voulu ( sculting mod par exp).  
Génération d'un UV map pour le mesh simple avec la taille que l'on souhaite ( new)
Ajouter un matrial avec texture image pour les deux meshs ( juste pour eviter un bug rendu).  

Etape 2:  
Passer le mesh hp en rendu de lumière smooth.  
Sélectionner le mesh hight poly puis en meme temps le mesh simple avec shift.  
Aller dans render properties.  
Sélectionner l'ancien moteur Cycles ( pas Eevee).  

Etape 3:  
Dans bake sélectionner type normal.  
Selectionner space Tangent et selected to active.  
Augmenter la ray distance pour que le rendu soit pas coupé ( ray > model, 10 value par exp).  
Lancé le rendu avec "Bake".  
Normalement, si les materials ont bien été add, il y a pas de soucis.  
Exporter l'image.  

https://www.youtube.com/watch?v=h24akA8K-40

https://www.youtube.com/watch?v=ToVkEk5O208