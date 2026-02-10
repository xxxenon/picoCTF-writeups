Como el nombre indica, haremos uso de burpsuite para capturar las request. Nos introducen a una web con un form sencillo, si lo llenamos vemos que llegamos a una pagina donde nos pide un 2FA, si capturamos esta request y en el repeater comenzamos a probar cosas, podemos notar que si cambiamos el parametro OTP de esta forma por ejemplo
![[Pasted image 20250801145712.png]]
obtenemos la flag 

```
picoCTF{#0TP_Bypvss_SuCc3$S_c94b61ac}
```
