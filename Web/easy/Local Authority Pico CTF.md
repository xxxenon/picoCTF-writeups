Este es un login, si probamos cualquier cosa no nos permite entrar. Si revisamos el codigo fuente notamos que esta en texto plano el codigo que se utiliza para autenticar. Vemos que hay una funcion que utiliza un filtro que en principio podemos pensar que esa es la validacion (esto es para despistarnos) pero si seguimos revisando el codigo notamos que se utiliza una funcion checkPassword que no se encuentra alli.
Si seguimos viendo el codigo fuente notamos lo siguiente 
```
<script src="[secure.js](view-source:http://saturn.picoctf.net:56495/secure.js)"></script>
```
En este archivo encontramos en texto plano lo que hace la funcion checkPassword
```
function checkPassword(username, password)
{
  if( username === 'admin' && password === 'strongPassword098765' )
  {
    return true;
  }
  else
  {
    return false;
  }
}
```

por ende al introducir estas credenciales obtenemos la flag
```
picoCTF{j5_15_7r4n5p4r3n7_05df90c8}
```

*nota al pie: tarde en darme cuenta de esta funcion checkpassword, al principio pense que se validaba algo con el filtro que se ve en el codigo fuente, intente recrear la funcion y ver que letras se filtraba de admin y administrator para tratar de ver si esas eran las credenciales pero no llegue a nada obviamente*
