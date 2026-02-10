En este nos presentan una web simple en el que hay dos botones uno cambia el fondo a rojo y otro a azul, leyendo el codigo fuente notamos que para el rojo se hace una request get a index.php y para el azul se hace una request post.
Si probamos hacer alguna request con PUT por ejemplo (con curl o en mi caso con burpsuite) vemos que el color cambia a blanco y obtenemos un signo de pregunta.
Podemos intentar con el resto de metodos http que hay pero viendo el nombre de la ctf podemos probar con HEAD y encontramos la flag
```
picoCTF{r3j3ct_th3_du4l1ty_775f2530}
```
