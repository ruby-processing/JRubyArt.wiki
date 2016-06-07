### Debian based system eg Mint, Ubuntu
Assuming you've got a half decent graphics card (NVIDIA, radeon) you should probably use non-free graphics driver.
*  Install jruby-9.1.2.0 to /opt creating symbolic links using update-alternatives for jruby, jgem etc
*  Set up `GEM_HOME` and `GEM_PATH` in your `.bashrc` (sensible is `~/.gem/ruby/2.3.0` however use real value for home not ~/)
*  gem install rake, minitest, bundler whatever you like

### ArchLinux

As above except `pacman -S jruby` to do system install of latest jruby (you will probably already have regular ruby, and openjdk installed). 

### All
```bash
gem install jruby_art
k9 setup install           # installs jruby-complete
k9 setup unpack_samples    # unpack samples to rp_samples in HOME directory
```

### Configuration
The `k9 setup install` creates a default configuration that may need editing (NB: if you want to test this tool you will need to delete / move any existing `config.yml`).
You only need to set JRUBY to false if you haven't got jruby installed, MAX_WATCH defaults to 20 unless set here

```bash
mkdir ~/.jruby_art
echo 'PROCESSING_ROOT: /home/tux/ruby-processing-3.1.1' >> ~/.jruby_art/config.yml
echo 'MAX_WATCH: 30' >> ~/.jruby_art/config.yml
echo "JRUBY: 'false'" >> ~/.jruby_art/config.yml
```

Or you could try running our vanilla processing [configuration sketch][sketch] from processing ide.

[sketch]:https://github.com/ruby-processing/Example-Sketches/blob/master/samples/JRubyArt/JRubyArt.pde
 
