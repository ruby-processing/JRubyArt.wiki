k9 será el comando que usemos para utilizar y correr los sketch en jruby_art, esta herramienta cuenta con ejemplos de código y unos comandos básicos, los ejemplos se encuentran y ejecutan así:

```bash
cd ~/k9_samples/contributed # Para entrar en la carpeta de los ejemplos.
rake # corre automaticamente toso los ejemplos incluidos en la carpeta contributed.
k9 --run jwishy.rb # Corre el sketch JWishy.
cd ~/k9_samples/processing_app/topics/shaders
rake # Corre automaticamente los sketchs de la carpeta shaders
k9 --run monjori.rb # Corre el sketch Monjori 
```

Las opciones que ofrece este comando son:

* **`k9 --create sketcj.rb` o `k9 -c sketcj.rb`:** Crea el sketch con el nombre que se le espesifique, además se le puede especificar el tamaño de la ventana agregando el número en pixeles referente al ancho y el alto déspues del nombre de sketch creado.

* **`k9 --run sketcj.rb` o `k9 -r sketcj.rb`:** Ejecuta el sketch.

* **`k9 --watch sketcj.rb` o `k9 -w sketcj.rb`:** Ejecuta el sketch, pero a diferencia de la opción --run, cada vez que se guarda una modificación el sketch se recarga automaticamente sin necesidad de ejecutarlo otra vez.

* **`k9 --live sketcj.rb` o `k9 -l sketcj.rb`:** Ejecuta el sketch en vivo, esta es la opción usada para hacer live coding ya que después de cada modificación integra el cambio sin recargar la ventana.

------------------
[<= Anterior] | [Inicio][] | [Siguiente =>]

[<= Anterior]:https://github.com/ruby-processing/JRubyArt/wiki/%23ES-2.-Configuraci%C3%B3n
[Siguiente =>]:https://github.com/ruby-processing/JRubyArt/wiki/%23ES-4.-Primer-sketch
[Inicio]:https://github.com/ruby-processing/JRubyArt/wiki/%23ES--0.-Tutorial-en-espa%C3%B1ol