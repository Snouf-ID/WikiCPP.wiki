https://polycount.com/discussion/219773/visible-normal-seams-when-baking-how-to-fix-that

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
### Bake Mode after photogrammetry:   
- exporter le mesh en obj sans ses normals, triangulate face et sans material pour le bake normal ( cette étape supprime les méta data que blender cache)
- faire de meme avec une version triangulate pour low poly, ou faire un instant mesh directement dessus. Si peur des méta data de instant mesh, refaire un import/export dans blender.
- une fois les deux mesh low poly et hight poly importé dans blender, sur la meme pose, faire une cage en dupliquant le lp.
- edit mode, alt + s, scale pour que rien dépasse, quitte a déplacer dernière face a la main.
- faire shader smooth pour all, pas de auto smooth si pas de hard edge.
- chacun son material
- dans le material de lp, faire une image texture (alt+a, search, image_texture). Choisir sans alpha.
Puis cliquer sur le bloc et sélectionner "non-color" plutot que srgb. Garder le bloc sélectionné. 
- selectionner avec ctrl les objets hp (ou l'objet si un seul), puis en dernier le lp.
- aller dans render (onglet a droite d'appareil photo)
Selectionner "cycle"
Bake type = normal (si diffuse, garder que color et pas les lumières)
selected to Active
Cage
Ray distance = 0.3 ?
cliquer sur bake.

## Normal :  
Faire un mesh low poly et un hight poly.  
Le Mesh low poly, supprimer le material par defaut et lui en faire un nouveau.  
Ajouter une "image texture" bloc dans la ShaderEditor view et faire une new image dans ce bloc.  
Passer en rendu Cycles a la place de Eevee. Sélectionner avec ctrl tout les hp model voulu pour le bake et en dernier le mesh low poly.
Cocher select to active et distance (Extrusion) avec un valeur cohérente (0.1?).  
Si les couleurs verte ou autre patch étrange apparaissent il faut légèrement scale le low poly model car il dépasse du hight poly.  
Si il y a des espaces tout lisses étranges c'est que l'extrusion est trop petite ! Il faut toujours garder cette valeur le plus petit possible malgré tout.  
Faire bake avec le mode sur "normal".  

## Normal HS :  
https://blenderartists.org/t/shade-smooth-not-working/1171858  

## Error Export :  
si il manque des parties au collada, enregister autre nom, selectionner animation/armature a droite, ect..  
si tout le model part dans tout les sens, faire le model -> apply -> position + scale/rot  


https://blender.stackexchange.com/questions/63672/in-edit-mode-is-it-possible-to-invert-selection  
http://designsync.com.au/how-to-save-your-vertex-edge-or-face-selections-in-blender%EF%BB%BF/  
https://blender.stackexchange.com/questions/19450/how-to-assign-a-specific-weight-to-vertices-instead-of-painting-it  
https://blender.stackexchange.com/questions/42778/how-to-merge-vertex-groups  

Le bake de couleur est pas bon, un peu trop dark, il faut prendre emit par exp : https://www-reddit-com.translate.goog/r/blenderhelp/comments/p9q9vt/baked_texture_colour_is_a_bit_darker_in_blender/?_x_tr_sl=en&_x_tr_tl=fr&_x_tr_hl=fr&_x_tr_pto=nui