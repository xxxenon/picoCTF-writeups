Nos presentan una web en la que nos pide una password. Si vemos el codigo fuente veremos que la validacion esta en un codigo totalmente obfuscado. Al principio estaba viendo como desobfuscarlo. Vi que el boton para validar llama a una funcion verify definida dentro de ese codigo ofuscado pero no llegue a mucho con eso.

Luego revisando la primera parte vi esta variable definida
```
var _0x5a46=['37115}','_again_3','this','Password\x20Verified','Incorrect\x20password','getElementById','value','substring','picoCTF{','not_this'];
```
Si prestamos atencion veremos que hay un elemento "picoCTF{" deduciendo que el resto de la flag se encuentra en esa lista pude formar la flag
```
picoCTF{not_this_again_337115}
```



Al final no hizo falta desobfuscar ese codigo (menos mal porque no entendia nada). Le pregunte a chat gpt como podria desofuscarlo y me dijo:
*El ofuscador guarda todas las cadenas en un array `_0x5a46` y luego **rota** el array en la IIFE. El indexador `_0x4b5b('0xN')` devuelve la cadena correspondiente (desplazada).*
Entiendo que se puede invertir esto, igualmente le pase el codigo y me lo tradujo en un segundo -> muy crack la ia