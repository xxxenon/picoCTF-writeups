de este no entendi mucho el proposito, nos presentan una web para verificar la password, el tema es que si leemos el codigo fuente notamos que la validacion solo se hace desde el cliente con esta funcion
```
function verify() { checkpass = document.getElementById("pass").value; split = 4; 
if (checkpass.substring(0, split) == 'pico') { 
if (checkpass.substring(split*6, split*7) == 'a3c8') { 
if (checkpass.substring(split, split*2) == 'CTF{') { 
if (checkpass.substring(split*4, split*5) == 'ts_p') { 
if (checkpass.substring(split*3, split*4) == 'lien') {
if (checkpass.substring(split*5, split*6) == 'lz_1') { 
if (checkpass.substring(split*2, split*3) == 'no_c') { 
if (checkpass.substring(split*7, split*8) == '9}') { 
alert("Password Verified") } } } } } } } } 
else { alert("Incorrect password"); } }
```
aca notamos que se parte la flag en 8 pedazos de hasta 4 caracteres, acomodando todo obtenemos
```
picoCTF{no_clients_plz_1a3c89}
```
