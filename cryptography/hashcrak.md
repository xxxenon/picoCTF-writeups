
Nos dan la conexion por netcat y vemos que nos imprimen un hash
482c811da5d5b4bc6d497ffa98491e38
y nos piden una contraseña.

Utilizamos hashcat para tratar de crackear el hash. Asumimos que es hash md5

| Comando                                         | Descripción                                                                                                                                  |
| ----------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------- |
| `hashcat -h`                                    | Muestra la ayuda integrada y la lista completa de opciones disponibles.                                                                      |
| `hashcat -a 0 -m 0 hash.txt rockyou.txt`        | Realiza un ataque de diccionario (modo 0) en hashes MD5 (tipo 0) utilizando la lista de palabras `rockyou.txt`.                              |
| `hashcat -a 3 -m 0 hash.txt ?a?a?a?a?a?a`       | Realiza un ataque de fuerza bruta (modo 3) en hashes MD5, probando todas las combinaciones posibles de 6 caracteres.                         |
| `hashcat -a 6 -m 0 hash.txt rockyou.txt ?d?d?d` | Realiza un ataque híbrido (modo 6) combinando cada palabra del diccionario con tres dígitos al final, simulando contraseñas como "admin123". |

Probamos primero darle con [rockyou](https://github.com/praetorian-inc/Hob0Rules/blob/master/wordlists/rockyou.txt.gz) y no encontramos candidatos (lo que hace hashcat es hashear todas las palabras que encuentra en el txt y compararlas con el que le pasamos)

con el siguiente comando
```
hashcat -a 0 -m 0 hash.txt rockyou.txt
```
obtenemos una coincidencia con *password123*

Al introducir esta pass nos ofrecen el siguiente hash b7a875fc1ea228b9061041b7cec4bd3c52ab3ce3.

Por medio de hash-identifier (una herramienta que esta en kali) vemos que posiblemente sea SHA-1

si utilizamos (sabiendo que -m 100 es para SHA-1) ---> esto lo podemos ver con hashcat -h
```
hashcat -a 0 -m 100 hash.txt rockyou.txt
```

obtenemos una coincidencia con *letmein* y nos dan el siguiente hash 916e8c4f79b25028c9e467f1eb8eee6d6bbdff965f9928310ad30a8d88697745 y vemos que posiblemente sea sha-256

```
hashcat -a 0 -m 1400 -O ./hash3 ./rockyou.txt
```
**Aca hago un disclaimer, en hash-identifier nos dicen que el hash es SHA-256 pero en hashcat si lo buscamos este 1400 aparece como SHA2-256 resultan ser lo mismo.**

Si ponemos esto obtenemos la password: *qwerty098*
con esto encontramos la flag
**picoCTF{UseStr0nG_h@shEs_&PaSswDs!_eb2f8459}**

