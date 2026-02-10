En este nos presentan un login. Nos dan unas credenciales para probar "test:Test123!"

Al loguearnos vemos un texto con un boton de logout.

Si analizamos con burpsuite el logueo notamos que al colocar las credenciales de test primero recibimos un 302 donde nos setean una cookie "token"
![[Pasted image 20260208030625.png]]

Si analizamos este jwt en jwt.io veremos un campo *role*
![[Pasted image 20260208030710.png]]

Obviamente la firma no la conocemos, pero por las dudas probamos modificar la segunda parte del jwt (que tiene el payload) para ver si no valida la firma. Al mandar un payload distinto vemos que nos da 401 por ende alguna validacion hay.

Otro truco que podemos hacer es armar un jwt sin algoritmo de encodeo. (no sabia que se podia hacer pero hablando con chatgpt parece que es algo comun)

![[Pasted image 20260208030904.png]]
Podemos poner en *"alg"* el valor none y esto hara que no haya ningun hasheo ni firma. Modificamos el payload para que tenga el role admin y probamos

Vemos un 200 con la flag
```
picoCTF{succ3ss_@u7h3nt1c@710n_3444eacf}
```


EXPLICACION:

Esto sucede porque desde el lado servidor primero valida que metodo de hasheo utiliza para comparar la firma y ver si esta alterado el payload. Al poner algoritmo none este paso se saltea ya que no hay ningun hasheo ni firma para comparar y en una api mal configurada (se confia en el algoritmo que viene por jwt y no se exige estrictamente una firma) puede dar lugar a que el payload sea aceptado sin validar nada. **La firma no existe y la función de validación omite la verificación criptográfica.**
La clave para evitar esto es que el algoritmo de hasheo lo maneje el servidor, de forma por ejemplo 
```
parse(token)
if alg NOT IN allowed_algorithms:
    reject

if alg == HS256:
    expected_signature = HMAC_SHA256(secret, header.payload)
    if signature != expected_signature:
        reject

accept(payload)
```
Rechazar todos los algoritmos salvo el que nosotros queramos usar.


Parece una boludes pero una validacion de este tipo
```
parse(token)
if header.alg == "none":
    skip signature verification
    return payload as valid
```
existio durante años en las librerias para validar jwt



Explicacion del jwt

Se compone de 3 partes : la primera es el algoritmo de hasheo que se utiliza. El segundo es el payload (la info que viaja) Estas dos estan Base64url encodeada. La tercera es la firma. Esta se construye de la siguiente forma
```
Jwt_input = "primeraParteEncodeada" + "." + "segundaParteEncodeada"

Firma = MetodoHasheo(Jwt_input,secret)
```

Aca el MetodoHasheo seria lo que hayamos puesto en la primer parte y el secret es una frase secreta que se utiliza para hashear conocida unicamente por el servidor (o asi deberia ser)

Entonces una vez que el servidor recibe un jwt, con el hasheo, el payload recibido y el secret generan un hash y lo comparan con la firma recibida. Si coinciden entonces el jwt no fue alterado.

Cabe aclarar que el jwt no esconde data ni trata de ocultarla, solo valida integridad.