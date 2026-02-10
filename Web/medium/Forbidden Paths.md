Nos muestran una web en la que podemos leer archivos pero nos dicen que no podemos poner path absolutos, nos dicen que la flag esta en el /flag.txt

En principio se me ocurrio probar path traversal, poner en el input cosas del estilo ../../../../../etc/passwd
y funciono. 

(al principio no se si habre puesto algo mal pero no me funcionaba, analice la request con burpsuite y todo, probaba diferentes path y diferentes url en la request pero no funcionaba hasta que volvi a intentar esto y funciono)

Nos dicen que la web se aloja en /usr/share/nginx/html asi que probamos poner
```
../../../../flag.txt
```
y obtenemos la flag
```
picoCTF{7h3_p47h_70_5ucc355_e5fe3d4d}
```
