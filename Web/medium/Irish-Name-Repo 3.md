Nos piden que nos loguiemos como ADMIN.

Probamos la tipica de 

```
';
'
' or 1=1;
' or 1=1; -- -
```
pero vemos que o falla el login, o tira error 500. Claramente con los errores 500 vemos que la query se rompe. Tira login failed con querys que no contengan letras (el 'or' por ejemplo).

Revisamos la request con burp. Vemos que el post que se hace al login.php 
![[Pasted image 20251118125227.png]]
Si ponemos ese debug en 1 vemos la query que se esta realizando. Vemos que n lo traduce a 'a'. Se esta haciendo una rotacion.
![[Pasted image 20251118125323.png]]
Vemos que la query si traduce mal. Podemos hacer la cuenta de cuantas letras se mueve, pero suponemos que es rot13 porque es la mas conocida. 

Sabiendo que es rot 13 armamos la query
```
password='+be+1+%3d+1%3b&debug=1
```
```
' be 1 = 1;
```
y obtenemos la flag

```
picoCTF{3v3n_m0r3_SQL_06a9db19}
```
