Un sketch créé en jruby_art a trois parties fundamentelles, lesquelles sont:

**La méthode setting:** Cette méthode a été établi en Processing de java, où elle s’est utilisée pour définir la taille, le mode, et HiDPI, en Processing normalement est une méthode cachée, au contre de jruby_art, où  cette méthode est explicite.

**La méthode setup:**  Cette méthode peut établir quelques caractéristiques de la méthode draw et de l’écran.

**La méthode draw:** Cette méthode a toutes les caractéristiques des objets qu’on regarde dans l’écran, sa principale caractéristique est être une boucle infini qui a la même durée que la fenêtre du sketch (Il est possible de modifier cette propriété en utilisant la méthode  setup)

```ruby
class Ejemplo1 < Processing::App
  def settings # La méthode settings.
    size 500, 500 # La taille de la fenêtre.
  end

  def setup # La méthode setup
    sketch_title 'Ejemplo1' # Le nom du sketch. 
    frame_rate 76 # Quantitié de frames par seconds. 
  end

  def draw # La méthode draw 
    background 0 # Une des caractéristiques de la fenêtre, dans ce cas, c'est la couleur du fond d'écran
  end
end 
```

[Code.](https://github.com/MoiRouhs/ejerciciosruby/blob/master/jruby_art/ejemplo1.rb)

-----------------------------
[<= Précédant][] | [Accueil][] | [Suivant =>][]

[<= Précédant]:https://github.com/ruby-processing/JRubyArt/wiki/%23FR-3.-K9
[Suivant =>]:https://github.com/ruby-processing/JRubyArt/wiki/%23FR-5.-Transposer-les-m%C3%A9thodes-de-Processing-%C3%A0-jruby_art
[Accueil]:https://github.com/ruby-processing/JRubyArt/wiki/%23FR-0.-Tutoriel-en-fran%C3%A7ais
