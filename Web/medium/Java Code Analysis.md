Aca nos dan una api en java para analizar y una web. Nos piden encontrar el pdf con la flag
Si entramos en la web con las credenciales que nos dan (user,user) veremos que se encuentra el pdf "Flag"
si entramos nos dira que no tenemos acceso. Revisamos el codigo java

Lo primero que buscamos en el codigo es la palabra "Admin" y vemos que aparece un archivo sql con la siguiente data

```
INSERT INTO roles VALUES ('Free', 1);  
INSERT INTO roles VALUES ('Basic', 2);  
INSERT INTO roles VALUES ('Premium', 3);  
INSERT INTO roles VALUES ('Admin', 4);
```

parece que en la bd hay distintos roles cargados y admin tiene id 4.

También revisamos la carpeta security y vemos que esta securizado con jwt y se valida la firma en JwtService.java
![[Pasted image 20251025223539.png]]
Vemos que se hashea con HS256
Buscamos ahora como se genera esa secret key

```
public JwtService(SecretGenerator secretGenerator){  
    this.SECRET_KEY = secretGenerator.getServerSecret();  
}
```
En la linea 26 de ese mismo archivo vemos que se encuentra el secretGenerator.
![[Pasted image 20251025223732.png]]
Vemos que el secret es "1234" y no es random.

Ahora podemos tomar con burpsuite la request que hacemos para ver el pdf flag (podemos navegar por la web y vemos tambien los controllers que el endpoint es /base/books/pdf/5). Alli encontramos el jwt del usuario user
si lo analizamos con jwt.io veremos que esta cargado con el role Free. Si ponemos el secret 1234 para que nos ponga la firma valida y modificamos el user role a "Admin" al hacer la request igual veremos que nos da error, aunque es distinto al anterior, si bien nos dice que no tenemos acceso, el mensaje parece ser de que algo salio mal con la request.

Probando vemos que si modificamos el userId a 2 obtenemos permisos y podemos ver el pdf 
![[Pasted image 20251025224116.png]]
```
picoCTF{w34k_jwt_n0t_g00d_602ce414}
```


En el archivo ReauthenticationFilter.java parece ser que tambien se valida si el userId matchea con su rol.
