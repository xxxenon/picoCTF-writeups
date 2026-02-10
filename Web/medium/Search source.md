Este se complico. En principio nos dicen que busquemos en el codigo fuente la flag.
Busque un rato pero no encontre nada.
Intente con burpsuite pero tampoco encontre nada.
Busque un write up luego de un tiempo, parece que la idea es hacer una busqueda medio automatizada por los distintos archivos y cosas en el codigo fuente, la verdad no me esperaba que fuera por aca este lab. 

Con el comando
```
wget -mpEk http://saturn.picoctf.net:64769
```
Nos podemos bajar la web con los componentes. Y con un grep podemos buscar por algo estilo "picoCTF"
```
grep -r 'picoCTF'
```
Y encontramos la flag dentro de 
```
css/style.css:/** banner_main picoCTF{1nsp3ti0n_0f_w3bpag3s_ec95fa49} **/
```

