~~Get the macros and commando files [here](https://github.com/monkstone/jedit4processing), you will need to edit GEM_HOME and GEM_PATH the beanshell macro to match your system, optionally you can also set JRUBY_OPTS here.~~ 

```java
/**
* k9.bsh by monkstone 18 December 2013 
* A jedit bean shell macro, to load environment, and call
* k9 commando menu
*
* You must edit GEM_HOME/GEM_PATH to match your system
*
*/
setenv("GEM_HOME", "/home/tux/.gem/ruby/2.0.0");
setenv("GEM_PATH", "/home/tux/.gem/ruby/2.0.0");
setenv("JRUBY_OPTS", "--2.0");    // seems to work for both vendored and installed jruby
new console.commando.CommandoDialog(view,"commando.k9");
```
~~You also need to provide the path to the k9 executable the first time you use the script (see below, for some reason setting the PATH environmental variable in the bsh macro above did not work).~~

![commando](https://lh3.googleusercontent.com/-04CHq-oSP8w/Uq1zH2XaliI/AAAAAAAAEQU/PbmBb-E4hRs/s370/commando.png)

Possibly only the fisica sketches still need to use the external jruby flag? (now we are setting the GEM_HOME in the bash script). Here is one of my favourites the bubble sketch running from jEdit.

![fisica](https://lh3.googleusercontent.com/-eFkKg_QRcvA/Uq1y7vCDB-I/AAAAAAAAEQI/yB41XH1f40c/s426/fisica.png)