
Nos presentan una pagina web simple en el que tenemos que ir buscando por partes la flag
la primera se encuentra en el codigo fuente 
```
picoCTF{t
```
la segunda esta en el archivo css.
```
h4ts_4_l0
```
la tercera nos da una pista el archivo js, nos dice 
*How can I keep Google from indexing my website?*
esto es una referencia a los archivos robots.txt que utiliza google para indexar las paginas, por ende si buscamos el archivo /robots.txt obtenemos la tercera parte
```
t_0f_pl4c
```
y nos deja una pista para la cuarta
*I think this is an apache server... can you Access the next flag?*
nos dice que es un apache, googleando rapidamente que archivos de configuracion tiene apache vemos el de 
/.htaccess donde se encuentra la 4 parte
```
3s_2_lO0k
```
y nos dejan la pista para la 5ta parte
*I love making websites on my Mac, I can Store a lot of information there.*

Esto hace referencia a un archivo .DS_Store que un **archivo oculto que crea automáticamente macOS** en cada carpeta que abrís en el Finder.
Por ende buscando /.DS_Store encontramos la ultima parte de la flag
```
_a69684fd}
```

```
picoCTF{th4ts_4_l0t_0f_pl4c3s_2_lO0k_a69684fd}
```