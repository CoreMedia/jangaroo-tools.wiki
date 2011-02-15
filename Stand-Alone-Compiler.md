If you want to use Jangaroo without Maven, here is a step-by-step description of how to set up and use a the compiler from the command line.

Lines starting with `>` are what you are supposed to type into a command shell, everything else is output.

Instructions are for Windows; if you use Linux or OS X, you have to replace `\` by `/`, `%VAR%` by `$VAR`, `;` inside `-classpath` by `:`, and `type` by `cat`. (It would be nice of you to submit a *nix version of this documentation!)

1. You need a Java JRE 1.6
2.  Download the following jars to a directory of your choice (say `C:\jooc`):  
    [jangaroo-compiler-0.8.1.jar](http://repo1.maven.org/maven2/net/jangaroo/jangaroo-compiler/0.8.1/jangaroo-compiler-0.8.1.jar)  
    [jangaroo-utils-0.8.1.jar](http://repo1.maven.org/maven2/net/jangaroo/jangaroo-utils/0.8.1/jangaroo-utils-0.8.1.jar)  
    [commons-cli-1.1.jar](http://repo1.maven.org/maven2/commons-cli/commons-cli/1.1/commons-cli-1.1.jar)  
    [java-cup-10k.jar](http://repo1.maven.org/maven2/edu/princeton/cup/java-cup/10k/java-cup-10k.jar)  
3.  Store this directory in an environment variable (note: if path contains spaces, you'll have to use quotes later, so better use a path without spaces):
```bat
>set JOOC=C:\jooc
```
4. Try starting the compiler, it should output usage instructions:
```bat
>java -jar %JOOC%\jangaroo-compiler-0.8.1.jar
usage: jooc [options] <file> ...
...
```
5. Now, download all needed Jangaroo Libraries to another directory (say `C:\jooc\libs`). For "HelloWorld", you need:  
    [jangaroo-runtime-0.8.1.jar](http://repo1.maven.org/maven2/net/jangaroo/jangaroo-runtime/0.8.1/jangaroo-runtime-0.8.1.jar)  
    [jangaroo-browser-0.8.2.jar](http://repo1.maven.org/maven2/net/jangaroo/jangaroo-browser/0.8.2/jangaroo-browser-0.8.2.jar)  
6. Store this directory in another environment variable:
```bat
>set JOOLIBS=C:\jooc\libs
```
7. Download the "HelloWorld" example and unpack to a third folder:  
    [jangaroo-compiler-0.8.1-examples.zip](http://repo1.maven.org/maven2/net/jangaroo/jangaroo-compiler/0.8.1/jangaroo-compiler-0.8.1-examples.zip)
8. In this third folder, go to the source subfolder:
```bat
>cd src\main
```
9. Now, compile net.jangaroo.example.HelloWorld (see [here](http://www.jangaroo.net/documentation/compiler/1636/cli.html) for documentation of all compiler parameters):
```bat
>java -jar %JOOC%\jangaroo-compiler-0.8.1.jar -v -g source
      -classpath %JOOLIBS%\jangaroo-runtime-0.8.1.jar;%JOOLIBS%\jangaroo-browser-0.8.2.jar  
      -sourcepath joo -d webapp\joo\classes joo\net\jangaroo\example\HelloWorld.as
-genarateapi: false
-g option values:
source=true
lines=false
Parsing src\main\joo\net\jangaroo\example\HelloWorld.as
Parsing jooc\libs\jangaroo-runtime-0.8.1.jar!META-INF/joo-api/String.as
Parsing jooc\libs\jangaroo-browser-0.8.2.jar!META-INF/joo-api/window.as
writing file: 'src\main\webapp\joo\classes\net\jangaroo\example\HelloWorld.js'
```
10. Unpack the libraries into the webapp directory:
```bat
>cd webapps
>"%JAVA_HOME%\bin\jar" -xf %JOOLIBS%\jangaroo-runtime-0.8.1.jar
>"%JAVA_HOME%\bin\jar" -xf %JOOLIBS%\jangaroo-browser-0.8.2.jar
```
11. By concatenating all libraries `*.module.js` files in the correct order, create `jangaroo-application.js`:
```bat
>type joo\jangaroo-runtime.module.js joo\jangaroo-browser.module.js > joo\jangaroo-application.js
```
12. Eventually, the complete Web app is assembled. You can now open the example in a browser:
```bat
>start webapp\helloWorld.html
```
