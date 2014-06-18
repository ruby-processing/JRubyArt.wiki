### Debian based system eg Aptosid, Ubuntu
I set this project up initially on a clean install of Aptosid (no java, no ruby), crappy nouveau driver for my NVIDIA graphics card with default linux kernel. To fix the graphics I compiled a custom kernel and installed the latest proprietary graphics drive from NVIDIA 331.79 ( _Ubuntu will do this for you but I hosed my last Kubuntu setup, messing with gdisk, and GPT partition tables_ ). Anyway a clean setup was good place to start.

*  Install early access release jdk8 (sensible place is /opt) use update-alternatives to install links for java, javac etc
*  Install apache-ant, again sensible place is /opt use update-alternatives to create symbolic links to ant
*  Install jdk1.7.0_60 (you only really need this if you are going to compile processing from source) you need not do update-alternatives for this version of java to compile processing you just need to `export JAVA_HOME=/opt/jdk1.7.0_60` before `ant linux-run` etc.
*  Install jruby-1.7.12 to /opt create symbolic links as before for jruby, jgem (and repeat them for ruby and gem, so that jruby is providing ruby and gem)
*  Set up `GEM_HOME` and `GEM_PATH` in your `.bashrc` (sensible is `~/.gem/ruby/2.0.0` however use real value for home not ~/)
*  gem install rake, minitest, bundler whatever you like

### ArchLinux

As above except `pacman -S jruby` to do system install of jruby (you will probably already have regular ruby, and openjdk installed). Also there is no update-alternatives, so you need a different method of specifiying java version.