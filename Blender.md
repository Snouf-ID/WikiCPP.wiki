### ALL Mode :  

déplacement droite/gauche.haut/bas view : **shift + drag_middel_mouse_button**  (before blender 2.8 it was shift or ctrl + MMB, see [this](https://blender.stackexchange.com/questions/121664/blender-2-8-panning-in-the-viewport))  
vue du dessus : **NumPad7**  
vue du gauche/droite/back/front : **NumPad1** || **ctr + NumPad1** || **NumPad3** || **ctr + NumPad3**  

### Edit Mode :  

add new vertex : select one vertex and use **ctrl+left-clic**  
merge two vertex : **alt+m**  
duplicate selection : **shift+d**  
split edge : **w -> subdivide** or **ctrl+e -> subdivide**  
selection : **b**  
extrude : **e**  
make face or edge with vertex/edge : **f**  
calculate normal : **shift+n** or **shift+ctrl+n** ( before 2.8 **ctrl+n** (face outside), **ctrl+shift+n** (face inside) )  
select connect only : **l** or **crtl+l**  
delete doublon : **ctrl+v -> remove double**  
selection cut to new object : **p -> selection**  

### Object Mode :  

fusion : **ctrl+j**  
select all : **a**  

### Animation Mode :  
24 keyframe = 1s si on est en rendu fps 24.  
60 keyframe = 1s si on est en rendu fps 60.  
Le frame time se change dans 3eme icone (imprimante, Dimensions, Frame rate)  
scale frame : **s** ( selectionner avant les frames avec clic ou A pour all )  
afficher le temps a la place des keyframes : **ctrl+t** 
lier l'objet aux bones (armature) : **ctrl+p**  
insert keyframe : **i**  
visibilité des os : menu coté droit, icon posture/os, **viewport -> name + visibility**  

### Bake Mode :  
https://www.youtube.com/watch?v=nJ0PM7m9TJc    
## Normal :  
Faire un mesh low poly et un hight poly.  
Le Mesh low poly, supprimer le material par defaut et lui en faire un nouveau.  
Ajouter une "image texture" bloc dans la ShaderEditor view et faire une new image dans ce bloc.  
Passer en rendu Cycles a la place de Eevee. Sélectionner avec ctrl tout les hp model voulu pour le bake et en dernier le mesh low poly.
Cocher select to active et distance (Extrusion) avec un valeur cohérente (0.1?).  
Si les couleurs verte ou autre patch étrange apparaissent il faut légèrement scale le low poly model car il dépasse du hight poly.  
Si il y a des espaces tout lisses étranges c'est que l'extrusion est trop petite ! Il faut toujours garder cette valeur le plus petit possible malgré tout.  
Faire bake avec le mode sur "normal".  

## Error Export :  
si il manque des parties au collada, enregister autre nom, selectionner animation/armature a droite, ect..  
si tout le model part dans tout les sens, faire le model -> apply -> position + scale/rot  


https://blender.stackexchange.com/questions/63672/in-edit-mode-is-it-possible-to-invert-selection  
http://designsync.com.au/how-to-save-your-vertex-edge-or-face-selections-in-blender%EF%BB%BF/  
https://blender.stackexchange.com/questions/19450/how-to-assign-a-specific-weight-to-vertices-instead-of-painting-it  
https://blender.stackexchange.com/questions/42778/how-to-merge-vertex-groups  
