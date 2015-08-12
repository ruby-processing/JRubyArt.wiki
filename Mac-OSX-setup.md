You will need at least jdk7+.
For some reason Mac user are big fans of RVM, use that to install jruby (you can get by without jruby install, unless you are building from source, but you need to use `k9 run` to run sketches).

### Regular install from rubygems.org

1. install processing-3.0b3

2. gem install jruby_art

3. k9 setup install ( _uses wget to download jruby-complete_ )

4. k9 setup unpack_samples ( _download and unpack examples_ )

### Configuration
You only need to set JRUBY to false if you haven't got jruby installed, MAX_WATCH defaults to 20 unless set here

```bash
mkdir ~/.jruby_art
echo 'PROCESSING_ROOT: /Applications/Processing.app/Contents/Java' >> ~/.jruby_art/config.yml
echo 'MAX_WATCH: 30' >> ~/.jruby_art/config.yml
echo "JRUBY: 'false'" >> ~/.jruby_art/config.yml
```
 
