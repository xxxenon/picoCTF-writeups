este nos dan una pagina con muchas banderas de paises, si analizamos la pagina y vemos las request, notamos que la bandera mas pesada de todas es la de Upanzi que es un pais que no existe. 
Descargamos la imagen y la analizamos con exiftool, strings, zsget, xxd pero no encontramos nada.

Googleando encontre que existe una forma de cifrar datos con python dentro de imagenes llamada stepic (como el titulo)
la verdad me costo encontrar un repo en python https://github.com/1049451037/stepic

Instalamos la libreria con ayuda de chatgpt (fue un quilombo, por las dudas usar entorno virtual de python)
```
source venv/bin/activate --> entorno virtual para no romper ninguna libreria
pip install . --> dentro de la carpeta donde tengamos stepic
pip install pillow

```
y con ayuda de este script (tambien de chat gpt)
```
from stepic import decode
from PIL import Image

img = Image.open("upz.png")
mensaje = decode(img)
print(mensaje)

```
obtenemos la flag
```
picoCTF{fl4g_h45_fl4g4a37da4c}
```
*para salir del entorno virtual simplemente escribimos deactivate*

