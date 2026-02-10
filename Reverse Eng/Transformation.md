
Nos dan la siguiente cadena de texto

```
灩捯䍔䙻ㄶ形楴獟楮獴㌴摟潦弸弲㘶㠴挲ぽ
```

Si buscamos un traductor o se lo damos a chat gpt veremos que esto no es chino como tal, si bien se usan caracteres del chino, japones, koreano no dice nada en si mismo. Esto se debe a que esta encodeado de alguna forma extraña. En el ctf nos dan la siguiente pista

```
''.join([chr((ord(flag[i]) << 8) + ord(flag[i + 1])) for i in range(0, len(flag), 2)])
```

si analizamos esto vemos lo siguiente

```
ord(flag[i]) se queda con el unicode de la letra en la posicion i (nos devuelve un numero entero en base 10)

ord(flag[i]) << 8 lo que hace es desplazar 8 bits a la izquierda 
[01000001] → [01000001][00000000]
    'A'         sigue siendo A   +   8 ceros
    

+ ord(flag[i + 1]) esto le suma a los 8 bits que quedan en 0 los bits de la siguiente letra
```

Supongamos el ejemplo que encodeamos AB con este metodo nos quedaria 01000001 01000010 el cual nos daria como caracter ASCII 䅂

Ahora lo que tenemos que hacer al saber como se encodea es hacer el metodo inverso. Es decir, separar la cadena de 16 bits en dos de 8 bits y quedarnos con cada valor ASCII

esto lo podemos hacer con
```
''.join(
    chr(ord(c) >> 8) + chr(ord(c) & 0xFF)
    for c in flag
```
con el primer termino nos quedamos con los 8 bits de la izq y con el segundo termino es una operacion bitwise AND que se queda con los 8 bits de la derecha

basicamente estamos haciendo una multiplicacion bit a bit de esta forma
```
val      = 01010000 01101001   (16 bits)
0xFF     = 00000000 11111111
--------------------------------
val & FF = 00000000 01101001
```


Si hacemos esto para la cadena inicial obtenemos
```
picoCTF{16_bits_inst34d_of_8_26684c20}
```