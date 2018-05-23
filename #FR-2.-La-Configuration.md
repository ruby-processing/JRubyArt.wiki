Avant de la creation du premier sketch, vous devez configurer le fichier ".config.yml", ce fichier en linux vous le trouvez dans le dossier "home", dans le dossier caché ".jruby_art", cest-à-dire que vous la trouverez dans:
```bash
home/utilisateur/.jruby_art/.config.yml
```

Le fichier .config.yml doit être la suivante information:
```yml
PROCESSING_ROOT: "/home/tux/processing-3.3.2" # Le nom "tux" doit être changé pour votre nom d'utilisateur.
sketchbook_path: "/home/tux/sketchbook"
MAX_WATCH: 30 
JRUBY: true # Si cette valeur est fausse, vous utiliseriez ruby en fois de Jruby.
template: bare # Il y a deux modèles différentes qui peuvent être creés dans un sketch "bare" et "class"
```

### Modèles ou template

C'est important connaître ls deux types de modèles que k9 peut creer, lesquels  sont:

#### 1. Le modèle class
Le modèle class est le sketch emballé dans une classe, ce modèle est aconseillé pour travailler avec le mode vif ou Live coding et sa structure est: 

```ruby
class Monsketch < Processing::App
  def settings
    size 200, 200
  end

  def setup
    sketch_title 'Mon sketch'
  end

  def draw

  end
end
```
**Note:** Comme coseil, on ne doit pas nommer cette classe avec les noms propres des classes de Ruby, par exemple "Array","String" entre autres, il est possible que la duplication du nom provoque de problème.

### Le modèle bare
Le modèle bare ou modèle nu ne se trouve pas emballé dans une classe, par cette raison il est plus difficile de l'utiliser dans le mode Live coding, sa structure est:

```ruby
def settings
  size 200, 200
end

def setup
  sketch_title 'Fred Sketch'
end

def draw

end
```

------------
[<= Précédant][] | [Accueil][] | [Suivant =>][]

[<= Précédant]:https://github.com/ruby-processing/JRubyArt/wiki/%23FR-1.-Les-Premi%C3%A8res-Pas
[Suivant =>]:https://github.com/ruby-processing/JRubyArt/wiki/%23FR-3.-K9
[Accueil]:https://github.com/ruby-processing/JRubyArt/wiki/%23FR-0.-Tutoriel-en-fran%C3%A7ais