Struct presque équivalent à l'interface blocks : C'est un regroupement de variable, surtout pour la lisibilité, car les uniforms sont toujours envoyés un à un et uniquement pour le shader courant ! Interface Block utilise juste la syntaxe in/out en plus.  

Uniform buffer objects ( Uniform block ) : mémoire allouée comme les autres buffers de Data ( position,normal, texture,...).  
Cela permet de partager des uniforms entre les shaders, de plus en packant leur mémoire. Il suffit pour chaque shader juste de rebind le GL_UNIFORM_BUFFER créé. Très utile pour les blocks redondant entre shader comme les matrices projection/view/ect..    

Attention, il faut être vigilant sur leur alignement mémoire : layout (std140)  

https://relativity.net.au/gaming/glsl/Structures.html  
https://learnopengl.com/Advanced-OpenGL/Advanced-GLSL  