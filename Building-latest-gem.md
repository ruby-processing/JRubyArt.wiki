You should (like ruby-processing) install [processing-3.0a5][] (this is only required to build latest version from source). The current version also requires a version of the processing video library (put video jar as a compile time dependency in the the lib folder, but remove before package wip). Copy contents of video/library to libraries/video/lib before package...

Then create a `~/.jruby_art/config.yml` config file, here is
what mine looks like on arch-linux

```ruby
---
PROCESSING_ROOT: /home/tux/processing-3.0a5

```
However unlike ruby-processing, the core jars become part of the gem and PROCESSING_ROOT is not used at runtime.

The following config should work on macosx

```ruby
---
PROCESSING_ROOT: /Applications/Processing.app/Contents/Java
```

To copy processing jars `rake processing_jars`

To compile extensions `jruby -S rake compile` _requires rake-compiler gem_

To build gem `jruby -S rake package`

To install `gem install --local pkg/jruby_art-XX.gem`


[processing-3.0a5]:https://processing.org/download/