Nos muestran un login, si intentamos acceder con cualquier user y pass vemos un texto que nos dice que no podemos acceder y pregunta si checkeamos las cookies.
Al revisar nuestras cookies vemos que se almaceno una con nombre secret_recipe y cierto valor 
```
cGljb0NURntjMDBrMWVfbTBuc3Rlcl9sMHZlc19jMDBraWVzXzA1N0JDQjUxfQ%3D%3D
```
a jzgar por los %3D parece que esta urlencoded
si lo desencodeamos obtenemos 

```
cGljb0NURntjMDBrMWVfbTBuc3Rlcl9sMHZlc19jMDBraWVzXzA1N0JDQjUxfQ==
```
y esto tiene toda la pinta de estar en base64, si desencodeamos obtenemos la flag
```
picoCTF{c00k1e_m0nster_l0ves_c00kies_057BCB51}
```
