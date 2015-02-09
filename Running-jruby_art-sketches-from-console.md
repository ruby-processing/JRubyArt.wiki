Assuming you are Mac or linux user, you will be happy running scripts from the console, to avoid path issues best advice is to `cd` to the directory containing the script you want to run. For class wrapped sketches you should mostly be able to run directly using jruby:-
```bash
jruby my_sketch.rb
```
for bare sketches or sketches with images/shaders you should use `k9 run`:-
```bash
k9 run my_sketch.rb
```