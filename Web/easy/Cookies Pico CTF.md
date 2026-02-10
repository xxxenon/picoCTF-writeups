Nos presentan una pagina con un buscador, si ponemos el texto que nos dice ahi y revisamos las cookies notamos que aparece una con nombre *name* y valor 1, este valor lo podemos modificar y darle refresh a la pagina
![[4d4e3044-5556-4ea3-bb67-1c2152e7bd1a.png]]
con esto vemos que el texto cambia, podemos seguir probando cambiando el valor a mano o podemos armarnos un script para que lo haga por nosotros, con ayuda de chatgpt arme este script simple en python 
```
import requests

url = "http://mercury.picoctf.net:29649/check"  

for i in range(1, 41):
    cookies = {'name': str(i)}
    response = requests.get(url, cookies=cookies)

    print(f"Probing name={i} | Status: {response.status_code} | Length: {len(response.text)}")

    if "picoCTF" in response.text: 
        print(">> Flag encontrada:")
        print(response.text)
        break

```

con este encontramos que en el valor 18 esta la flag
```
picoCTF{3v3ry1_l0v3s_c00k135_a1f5bdb7}
```
