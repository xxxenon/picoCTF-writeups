Esta es bastante sencilla.
Nos ponen una web con un boton que nos redirige a una pagina como invitado y dentro de ella nos dice que no nos pueden mostrar nada porque no tenemos permisos.

Si vemos el codigo fuente veremos que hay un archivo js referenciado con el siguiente codigo
```
function continueAsGuest()
{
  window.location.href = '/check.php';
  document.cookie = "isAdmin=0";
}
```

Ahi vemos que se setea una cookie con el valor isAdmin=0

Si revisamos las cookies la veremos alli y modificamos el valor a 1 y recargamos la web. Ahi nos aparecera la flag
```
picoCTF{gr4d3_A_c00k13_5d2505be}
```
