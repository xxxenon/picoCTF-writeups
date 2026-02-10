nos dan una imagen red.png. 
Analizamos primero con strings y no vemos nada raro, simplemente lo que parece ser un poema. Lo googleamos pero nada raro.
Analizamos con exiftool y nuevamente no vemos nada raro.
Aca googleando encontre *zsget* que es una herramienta para **steganografia** (el arte de ocultar cosas en audios, imagenes, etc) dejo un ejemplo de chat gpt porque me parece interesante

Una imagen está compuesta por **píxeles**, y cada píxel tiene 3 (o 4) canales:

- **R (rojo)**
    
- **G (verde)**
    
- **B (azul)**
    
- (opcionalmente **A (alfa/transparencia)**)
    

Cada canal es un número entre 0 y 255 → que se representa como 8 bits.

Por ejemplo, este color:

|Canal|Valor decimal|Binario|
|---|---|---|
|R|255|`11111111`|
|G|128|`10000000`|
|B|64|`01000000`|

Supongamos que quiero esconder el texto `"H"` (letra `H` = `01001000` en binario).  
Puedo tomar 8 píxeles de una imagen y reemplazar el **LSB de cada canal rojo** con cada bit de esa letra:

| Pixel # | Canal R (original) | Nuevo bit LSB | Canal R (nuevo) |
| ------- | ------------------ | ------------- | --------------- |
| 1       | `11001001`         | 0             | `11001000`      |
| 2       | `10111011`         | 1             | `10111011`      |
| 3       | `01100100`         | 0             | `01100100`      |
| 4       | `10000010`         | 0             | `10000010`      |
| 5       | `11011010`         | 1             | `11011011`      |
| 6       | `10101011`         | 0             | `10101010`      |
| 7       | `11101111`         | 0             | `11101110`      |
| 8       | `10010110`         | 0             | `10010110`      |
Ahora esa imagen **tiene una letra escondida** en los bits menos significativos del canal rojo.

Entonces lo que hace `zsteg` es:

- Leer todos los **LSB de cada canal** (rojo, verde, azul, etc.).
    
- Probar diferentes combinaciones (bit 1, bit 2, canales mezclados, reverso, etc.).
    
- Ver si al juntar esos bits **forman texto, cabeceras de archivos, o patrones legibles**.

Analizamos la imagen con zsget y obtenemos
```
└─$ ~/.local/share/gem/ruby/3.1.0/bin/zsteg red.png 
meta Poem           .. text: "Crimson heart, vibrant and bold,\nHearts flutter at your sight.\nEvenings glow softly red,\nCherries burst with sweet life.\nKisses linger with your warmth.\nLove deep as merlot.\nScarlet leaves falling softly,\nBold in every stroke."                                                                                                                                                            
b1,rgba,lsb,xy      .. text: "cGljb0NURntyM2RfMXNfdGgzX3VsdDFtNHQzX2N1cjNfZjByXzU0ZG4zNTVffQ==cGljb0NURntyM2RfMXNfdGgzX3VsdDFtNHQzX2N1cjNfZjByXzU0ZG4zNTVffQ==cGljb0NURntyM2RfMXNfdGgzX3VsdDFtNHQzX2N1cjNfZjByXzU0ZG4zNTVffQ==cGljb0NURntyM2RfMXNfdGgzX3VsdDFtNHQzX2N1cjNfZjByXzU0ZG4zNTVffQ=="                                                                                                                                     
b1,rgba,msb,xy      .. file: OpenPGP Public Key
b2,g,lsb,xy         .. text: "ET@UETPETUUT@TUUTD@PDUDDDPE"
b2,rgb,lsb,xy       .. file: OpenPGP Secret Key
b2,bgr,msb,xy       .. file: OpenPGP Public Key
b2,rgba,lsb,xy      .. file: OpenPGP Secret Key
b2,rgba,msb,xy      .. text: "CIkiiiII"
b2,abgr,lsb,xy      .. file: OpenPGP Secret Key
b2,abgr,msb,xy      .. text: "iiiaakikk"
b3,rgba,msb,xy      .. text: "#wb#wp#7p"
b3,abgr,msb,xy      .. text: "7r'wb#7p"
b4,b,lsb,xy         .. file: 0421 Alliant compact executable not stripped

```

observamos un texto que parece ser base 64, si lo desencodeamos encontramos en una parte la flag
```
picoCTF{r3d_1s_th3_ult1m4t3_cur3_f0r_54dn355_}
```
