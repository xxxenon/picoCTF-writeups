Nos presentan una web normal, nos indican que tratemos de inspeccionar la pagina, si hacemos eso en la seccion About me encontraremos 

```
 <section class="about" notify_true="cGljb0NURnt3ZWJfc3VjYzNzc2Z1bGx5X2QzYzBkZWRfZjZmNmI3OGF9">
   <h1>
    Try inspecting the page!! You might find it there
   </h1>
   <!-- .about-container -->
  </section>
```
Ese valor notify_true llama la atencion, probamos decodificarlo en base 64 y obtenemos la flag

```
picoCTF{web_succ3ssfully_d3c0ded_f6f6b78a}
```
