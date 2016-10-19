You will need at least jdk8+.
For some reason MacOS users are big fans of RVM, and use that to install jruby (but you might find it difficult to install jruby-9.1.2.0 release with rvm, personally I think rvm sucks, and is best avoided rbenv is probably better but you might not really need either crutch).

### Regular install from rubygems.org

1. install processing-3.2.1

2. gem install jruby_art

3. k9 --install ( _uses wget to download jruby-complete_ )

Also unpacks samples ( _and attempts to create_ `~/.jruby_art/config.yml` if it does not exist sees below)

### Configuration
From jruby-art-1.2.5 you can use `k9 --install` to create a default configuration (will not over-write an existing configuration, so to test delete/mv existing config.yml). 
You only need to set JRUBY to false if you haven't got jruby installed, MAX_WATCH defaults to 32 unless set here
If you prefer hair shirts you can create a custom config before install:-
```bash
mkdir ~/.jruby_art
echo 'PROCESSING_ROOT: /Applications/Processing.app/Contents/Java' >> ~/.jruby_art/config.yml
echo "JRUBY: false" >> ~/.jruby_art/config.yml
echo "sketchbook_path: /Users/your_name/Documents/Processing" >> ~/.jruby_art/config.yml
echo 'template: bare' >> ~/.jruby_art/config.yml
echo 'MAX_WATCH: 30' >> ~/.jruby_art/config.yml
```

 

