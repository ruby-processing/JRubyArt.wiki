Assuming you are Mac or linux user, you will be happy running scripts from the console, to avoid path issues best advice is to `cd` to the directory containing the script you want to run:-

```bash
k9 run my_sketch.rb
```

for bare sketches or sketches with images/shaders you should use `--nojruby` flag ro use jruby-complete instead of an installed version of jruby:-

```bash
k9 --nojruby run my_sketch.rb
```