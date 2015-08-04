You will need at least jdk7+.
For some reason Mac user are big fans of RVM, use that to install jruby (you can get by without jruby install, unless you are building from source, but you need to use `k9 run` to run sketches).

### Regular install from rubygems.org

1. gem install jruby_art

2. k9 setup install (uses wget to download jruby-complete 

3. k9 setup unpack_samples (download and unpack examples)



### Configuration
```bash
mkdir ~/.jruby_art
echo 'PROCESSING_ROOT: /Applications/Processing.app/Contents/Java' >> ~/.jruby_art/config.yml
echo 'MAX_WATCH: 30' >> ~/.jruby_art/config.yml
echo "JRUBY: 'true'" >> ~/.jruby_art/config.yml
```
 
