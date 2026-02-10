Bueno esta nos dicen que la flag esta en el server pero no necesariamente dentro de la pagina web. 
Arranque buscando en todos los archivos que podemos obtener con

```
wget -mpEK
```

pero no encontré nada raro.

Me puse a revisar las request que hace la pagina con el inspector (f12) y tampoco encontré nada.

Luego de un tiempo relacioné el nombre del lab con el archivo robots.txt... 
Si vamos al archivo veremos el siguiente texto
```
User-agent *
Disallow: /cgi-bin/
Think you have seen your flag or want to keep looking.

ZmxhZzEudHh0;anMvbXlmaW
anMvbXlmaWxlLnR4dA==
svssshjweuiwl;oiho.bsvdaslejg
Disallow: /wp-admin/
```

Vemos ahi varios strings que parecerian ser textos encodeados, Si desencodeamos todo como base64 nos dara algo que no tiene mucho sentido.
![[Pasted image 20251121123102.png]]
Vemos ahi un flag1 y otras cosas pero intente buscar cosas del estilo /flag.txt, /flag1.txt, /js/flag1.txt pero no encontre nada.

Luego se me ocurrió ver los strings por separado. Si desencodeamos el segundo string obtenemos
```
js/myfile.txt
```
y buscando el archivo obtenemos la flag
```
picoCTF{Who_D03sN7_L1k5_90B0T5_718c9043}
```
