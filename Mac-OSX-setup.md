You will need at least jdk7+.
For some reason Mac user are big fans of RVM, use that to install jruby (you can get by without jruby install, unless you are building from source, but you need to use `k9 run` to run sketches).

### Regular install from rubygems.org

1. gem install jruby_art --pre

2. k9 setup install (uses curl to download jruby-complete and examples)

### Netbeans install

Otherwise why give [netbeans](https://netbeans.org/kb/articles/mac.html) a try see how to install jruby_art on [netbeans here](https://github.com/ruby-processing/JRubyArt/wiki/Netbeans-as-a-jruby_art-ide).

### Development version
Use git to clone this repo, you will also need an installed version of vanilla processing
```bash
mkdir ~/.jruby_art
echo 'PROCESSING_ROOT: /Applications/Processing.app/Contents/Java' >> ~/.jruby_art/config.yml
cd 'JRubyArt'
jruby -S rake processing_jars # copies required processing jars
jruby -S rake compile         # compiles vecmath library etc
jruby -S rake package         # package gem
gem install --local pkg/jruby_art-{version}.gem
k9 setup install
```
 
