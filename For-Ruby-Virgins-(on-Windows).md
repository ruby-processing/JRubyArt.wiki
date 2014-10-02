### Processing
I'm assuming that you've got the latest version of processing installed?

### Installing jruby
At a minimum you will also need to java installed ( _preferably `jdk1.8.0` early release, otherwise install `jdk1.7.0_51`_ ), you cannot rely on the version included with processing. You will also need a version of ruby installed, preferably jruby-1.7.10, which you can get here [windows installer](http://jruby.org/download). You can get by with a regular ruby installation (at least version 1.9.3), but you would not be able to use other ruby gems in your sketches, unless you install jruby.

### Install rake and minitest
`gem install rake`

`gem install rspec`

`gem install minitest`

### Set the PROCESSING_ROOT
Run [SetProcessingRoot.pde](https://gist.github.com/monkstone/7934196) in the processing ide

### Build and Install JRubyArt
~~Clone this repository, do `rake` to build and test the gem~~

~~Or just `rake install` to skip the tests (you won't need minitest), if you haven't got wget installed you could just download jruby-complete and put it in the repos vendors folder.~~

~~Assuming you've got wget installed you can then run `install_jruby_dev` to install jruby-complete to the installed JRubyArt gem. If you haven't got wget installed you could just download jruby-complete and put it in the installed gems vendors folder and re-run the `install_jruby_dev`.~~

### Choose a suitable development environment
~~[jEdit](https://github.com/monkstone/JRubyArt/wiki/Using-jEdit-as-your-JrubyArt-Ide) is probably a good choice on windows (to develop JRubyArt on windows [netbeans with a jruby plugin](http://learning-ruby-processing.blogspot.co.uk/2013/12/developing-jrubyart-with-netbeans.html) is a must)~~