You will need at least jdk8+.
For some reason Mac user are big fans of RVM, and use that to install jruby (but you might find it difficult to install jruby-9.1.2.0 release with rvm, personally I think rvm sucks, and is best avoided rbenv is probably better but you might not really need either crutch).

### Regular install from rubygems.org

1. install processing-3.1.1

2. gem install jruby_art

3. k9 setup install ( _uses wget to download jruby-complete_ )

4. k9 setup unpack_samples ( _download and unpack examples_ )

### Configuration
From jruby-art-1.1.2 you can use `k9 setup install` to create a default configuration (will not over-write an existing configuration, so to test delete/mv existing config.yml). 
You only need to set JRUBY to false if you haven't got jruby installed, MAX_WATCH defaults to 20 unless set here

```bash
mkdir ~/.jruby_art
echo 'PROCESSING_ROOT: /Applications/Processing.app/Contents/Java' >> ~/.jruby_art/config.yml
echo 'MAX_WATCH: 30' >> ~/.jruby_art/config.yml
echo "JRUBY: 'false'" >> ~/.jruby_art/config.yml
```
 
Or you could try running our vanilla processing [configuration sketch][sketch] from processing ide.

[sketch]:https://github.com/ruby-processing/Example-Sketches/blob/master/samples/JRubyArt/JRubyArt.pde
 

