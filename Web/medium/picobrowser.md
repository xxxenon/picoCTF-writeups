Aca nos dan una web en la que si accedemos normalmente nos ponen un boton que deberia imprimir la flag pero nos da un error 
```
You're not picobrowser! Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/141.0.0.0 Safari/537.36
```
Esto suena a que tenemos que modificar el header user-agent el cual envia la info del navegador que utilizamos

Interceptamos la request con burpsuit y en la parte de user-agent ponemos "picobrowser" y vemos que funciona a la primera y encontramos la flag
```
picoCTF{p1c0_s3cr3t_ag3nt_e9b160d0}
```