Nos presentan una web simple con varios directorios para explorar. Si revisamos el codigo fuente vemos esta parte

```
<!-- Message --> <div class="mb-4"> <p class="text-gray-800">Explore backend development with us <a href="[](view-source:http://verbal-sleep.picoctf.net:60939/)" class="text-blue-600">#nodejs</a> , <a href="[](view-source:http://verbal-sleep.picoctf.net:60939/)" class="text-blue-600">#swagger UI</a> , <a href="[/api-docs](view-source:http://verbal-sleep.picoctf.net:60939/api-docs)" class="text-blue-600 hover:underline">#API Documentation</a> </p> </div>
```

donde parece que hay un directorio /api-docs, es decir que el swagger esta activo, alli podremos ver distintos endpoints entre ellos el de /heapdump. Al ir a ese endpoint vemos un monton de strings. Si buscamos algo tipo "Pico" veremos la flag.

```
picoCTF{Pat!3nt_15_Th3_K3y_46022a05}
```
