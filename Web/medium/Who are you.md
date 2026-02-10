Este se me complico un poco
Nos dan una web normal que nos pregunta quienes somos.
Si accedemos con burpsuite veremos que nos dice que solo podemos acceder desde PicoBrowser

A la request modificamos

```
User-Agent: PicoBrowser
```

Luego nos dice que no confia en usuarios que vengan de otras paginas, esto hace referencia al header referer que dice desde que pagina vinimos, por ende lo ponemos en la request
```
Referer:http://mercury.picoctf.net:34588/
```
Con esto nos dice que la pagina solo era visible hasta 2018. Buscamos en internet como poner un header con la fecha y ponemos
```
Date: Mon, 01 Oct 2018 00:00:00 GMT
```
Ahora nos dice que solo acepta usuarios de Sweden
Aca se me complico porque estaba buscando headers para poner paises pero ninguno me funcionaba, le pregunte a chat gpt y tampoco encontre hasta que probe los siguientes

```
CF-IPCountry: SE
X-Forwarded-For: 102.177.23.1
```

El x-forwarded dice la ip desde la que se manda la request, entiendo que el header de arriba dicta de que pais proviene esa ip. Probe poner el CF-IPCountry: SE solo pero no me funciono hasta que puse el de x-forwarded-for.
(tampoco funciona con cualquier ip, entiendo que debe ser valida de suecia, esto es facil de encontrar buscando sweden ips en google)

Luego nos dice que no sabe si hablamos sueco, esto hace referencia al header de idiomas aceptados, lo buscamos rapidamente en internet

```
Accept-Language: sv-SE,sv;q=0.9
```

Con esto ya encontramos la flag

```
picoCTF{http_h34d3rs_v3ry_c0Ol_much_w0w_79e451a7}
```