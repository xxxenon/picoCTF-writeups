Nos dan una web basica, si vemos el codigo fuente veremos que una imagen sale del path
```
/secret/assets/
```
Si accedemos al path secret/ veremos otra web en la que en el codigo fuente veremos otro directorio
```
/secret/hidden/file.css
```
A veces me tira error si intento acceder a secret/hidden/ nos tira error, pero si ponemos 
```
/secret/hidden/file.css/..
```
Nos dejara acceder y veremos un login, en el codigo fuente veremos 
```
/secret/hidden/superhidden/login.css
```
Este directorio superhidden/ tendra la flag en el codigo fuente

```
picoCTF{succ3ss_@h3n1c@10n_39849bcf}
```

