Jruby_art es una implementación de processing en ruby por tal motivo usa los mismo métodos que este, pero no comparte la misma morfología, es decir que no se escriben igual, por tal motivo debemos saber como transformarlo de processing a jruby_art, el proceso es muy simple. todos los métodos que tengan una estructura de camelcase [^1] deben anteponerse un guion bajo ala mayúscula intermedia y esta ponerla en minúscula.

**Ejemplo:**

  * noCursor() = no_cursor
  * stroleWeight() = stroke_weight
  * mouseX = mouse_x

[Métodos processing](https://processing.org/reference/)

[^1]:Es un estilo de escritura que se aplica a frases o palabras compuestas. El nombre se debe a que las mayúsculas a lo largo de una palabra en CamelCase se asemejan a las jorobas de un camello.

-----------------------
[<= Anterior] | [Siguiente =>]

[<= Anterior]:https://github.com/ruby-processing/JRubyArt/wiki/%23ES-4.-Primer-sketch
[Siguiente =>]:https://github.com/ruby-processing/JRubyArt/wiki