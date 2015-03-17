### Debian based system eg Mint, Ubuntu
Assuming you've got a half decent graphics card (NVIDIA, radeon) you should probably use non-free graphics driver.
*  Install jruby-1.7.19 to /opt creating symbolic links using update-alternatives for jruby, jgem etc
*  Set up `GEM_HOME` and `GEM_PATH` in your `.bashrc` (sensible is `~/.gem/ruby/2.2.0` however use real value for home not ~/)
*  gem install rake, minitest, bundler whatever you like

### ArchLinux

As above except `pacman -S jruby` to do system install of latest jruby (you will probably already have regular ruby, and openjdk installed). 

### All
```bash
gem install jruby_art --pre
k9 setup install
```

### Development version 
see [MacOSX][], but adjust the PROCESSING_HOME to match your system.

[MacOSX]:https://github.com/ruby-processing/JRubyArt/wiki/Mac-OSX-setup