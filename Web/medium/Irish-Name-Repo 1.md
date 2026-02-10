Nos presentan una web normal, si vamos a la parte de login analizamos el codigo fuente y no encontramos nada raro.
Podemos intentar lo basico, poner una
```
 ' 
```
en alguno de los campos.
Si lo probamos en el campo user por ejemplo vemos que se rompe la pagina.

Intentamos
```
';
```
Y vemos que nos tira login failed. Esto es buena noticia porque no tira 500 si no un error de validacion. Con lo cual podemos suponer que estamos inyectando codigo sql

intentamos el payload basico

```
' or 1=1;
```
y obtenemos la flag
```
picoCTF{s0m3_SQL_fb3fe2ad}
```
