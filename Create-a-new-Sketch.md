You can create template sketches as follows:-
```bash
# basic bare sketch
k9 --create my_sketch 200 200
```

```bash
# basic bare P3D sketch 
k9 --create my_sketch 200 200 p3d
```

```bash
# basic class or emacs wrapped sketch
k9 create my_sketch 200 200
```
But with `template: class` or `template: emacs` in `~/.jruby_art/config.yml`
```bash
# basic class or emacs wrapped sketch see above
k9 create my_sketch 200 200 p3d
```