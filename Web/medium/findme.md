Nos presentan una web simple, nos piden loguearnos con las credenciales test : test!

Nos muestran una cajita que se supone es para buscar cosas dentro del servidor, podemos probar lo que queramos pero no va a funcionar. Si vemos el codigo fuente veremos que esa funcion search() no hace absolutamente nada (hay un return false al final)
Intente ver si habia campos escondidos o podia intentar hacer algo con los queryparams. 

Me puse a analizar la request que hacia dentro de la pagina con burpsuite pero no encontre nada.

La pista nos dice que veamos si hay redirecciones.

Como no encontre nada en la pagina home luego de loguearme decidi revisar las request desde el principio antes de loguearme con burpsuite

Ahi encontre que luego de loguearnos nos redirige a 
```
/next-page/id=cGljb0NURntwcm94aWVzX2Fs
```
en principio no parece nada raro, la redireccion nos da lugar a otra redireccion a 
```
/next-page/id=bF90aGVfd2F5X2JlNzE2ZDhlfQ=="
```
y esta ultima nos redirige a /home

Estuve probando poner varias urls para ver si podia romper esas webs intermedias pero no encontre nada. Simplemente me tiraban errores genericos o 404.

En un momento se me ocurrio analizar ese id, se me ocurrio que podia estar encodeado, probe el basico base64 y encontre que el primer id es
```
picoCTF{proxies_al
```
y con esto desencodeando el segundo id obtenemos la flag
```
picoCTF{proxies_all_the_way_be716d8e}
```
