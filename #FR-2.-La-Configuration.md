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