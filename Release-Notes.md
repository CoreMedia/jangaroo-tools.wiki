h1. Jangaroo Release Notes

h2. Version 0.8

h3. Version 0.8.5
*EXML*: 
* To specify a custom Ext JS object that may be used in a EXML component,
  you no longer specify configuration attributes by means of ASDoc annotations like `@cfg`.
  Instead, you provide a separate configuration class that specifies the configuration interface
  of your component. The following rules for developing config classes apply:
** The config class must directly or indirectly inherit from `joo.JavaScriptObject`,
  so that it does not receive the `constructor` property present in normal Jangaroo classes.
** It may be used as the type of the constructor of the configured class.
** In the case of components, it must contain an ActionScript class annotation of the form
  `[ExtConfig(target="mypackage.MyComponent", xtype)]` to declare the component class
  instantiated by way of the config class. This makes sure that the component is
  registered with Ext JS as soon as the config class is first accessed.
** In the case of plugins, it must contain an ActionScript class annotation of the form
  `[ExtConfig(target="mypackage.MyPlugin", ptype)]` to declare the plugin class
  instantiated by way of the config class. This makes sure that the plugin is
  registered with Ext JS as soon as the config class is first accessed.
** For each configuration attribute, it must define a native getter function
  with the name of the configuration attribute, like
  `public native function get myProperty():String` with an appropriate type.
** At your option, it may also define a matching native setter function
  for updating the config object in a type-safe way.
** It must define a constructor with a argument typed as `Object`, which it passes
  to its superclass constructor.
** At your option, you may also specify config classes for actions. Use
  `[ExtConfig(target="mypackage.MyAction")]` as the class annotation in this case.
** By convention, the config classes of one module should be placed
  in a single package. Config class names should start with a lower-case character,
  whereas component or plugin class names should start with an upper-case character.
  Where possible, the names of the classes should be identical except for
  capitalization.

h3. Version 0.8.4

04/06/2011

* *EXML*: Generated code now uses AS3-compatible initializer, allowing to generate ASDoc.
* *Compiler*: Even if the rest parameter is the only one, use @Array.prototype.slice@, so that the @arguments@ object is always converted to a real @Array@.
* *Runtime*: fix: @Vector$object@ not defined in non-debug mode.

h3. Version 0.8.3

03/11/2011

* *Runtime*: fix: broken @boundMethod@ works again, and better as before (see "correctly binding non-existent..." below)

h3. Version 0.8.2

03/11/2011

* *Runtime*: _*broken*_: @boundMethod@ broken. It no longer returns the same function when invoked twice with the same object and method name.
* *Compiler+Runtime:* support for @Vector.<Type>@: type annotations, initializers (both @Vector.<String>(["foo", "bar"])@ and @new <String>["foo", "bar"]@). At runtime, a @Vector@ is simply an @Array@, but you don't need to change your Flash 10 source code and profit when using static type checking tools (IDE, Flex compiler, ASDoc).
* *Runtime*: fix: correctly binding non-existent or non-function members, which now returns the original member (usually @undefined@), not a broken function.
* *Compiler:* change: package all dependencies into compiler jar
* *Compiler:* fix super invocation bug (occurred when using @super.x()@ without overriding method @x@)
* *Compiler:* fix: absolute @[Embed(...)]@ paths were interpreted as relative to the current directory
* *Compiler:* fix: in variable declaration @a:*=undefined@ without white-space, @*=@ was mistakenly parsed as the "multiply-and-assign" operator. To fix this, @:*@ is now parsed as a single token and handled as "any type". Note that @a: *= undefined@ still incorrectly produces a syntax error.
* *Compiler:* fix: incorrect syntax error on @return ++x;@
* *Runtime:* fix @is@ (and thus @as@) for @int@ and @uint@
* *Runtime:* new: experimental support for embedding text resources (loaded via XHR)
* *Maven:* change: default of @properties@ goal to look for .properties files under @src/main/joo@ instead of @src/main/resources@. This is consistent with EXML, which also places files that generate AS3 code under @src/main/joo@.
* *Maven:* new: EXML Maven goal: @test-extxml@, bound to phase @generate-test-sources@, compiles @*.exml@ files in @${project.build.testSourceDirectory}@ into @target/generates-test-sources/joo@. Thus, you can write AS3 test code in EXML!
* *Maven:* fix: do not re-compile production sources in goal @testCompile@, instead compile _generated_ test sources.
* *EXML*: change: Ext AS code generated from EXML now applies the handed-in configuration over its own defaults, not the other way round as previously. Thus, you can override a component default configuration when using it.
* *EXML*: change: declarative Ext Actions now work much more predictably: they no longer lose their identity (get copied) or force early creation of the containing component.

h3. Version 0.8.1

02/04/2011

* *Compiler:* fix: correct API code generation for namespaces and for constructors to make API stubs work with ASDoc
* *Runtime:* fix: cleaned up and documented Jangaroo bootstrap API. Now debugging mode also works in IE, since we no longer use nester document.write() scripts
* *Runtime:* Got rid of separate @publicConstructor@ that delegates to the supplied constructor function. Now, the initializing constructor is replaced directly by the supplied constructor function and all static members are attached to the new constructor. This eliminates the function call overhead that used to be there when constructing Jangaroo objects (runtime performance) and makes stack traces and JavaScript profiles more readable, since the supplied constructor function actually has the class name as function name. Instead of setting the "constructor" property on every single instance creation, we now set it in the corresponding prototype (like Ext JS does), which is more efficient.
* *Runtime*: fix: @joo.classLoader.complete()@ callbacks might be called more than once in IE
* *Runtime*: change: also allow @#joo.debug=true@ (not only @#joo.debug@) to activate single-class-loading debug mode
* *Runtime*: fix helper classes in IE (broke in 0.8.0)
* *Runtime*: change: complemented built-in classes and updated their ASDoc from the Adobe live docs
* *Maven*: change: moved @jangaroo-lifecycle@ into @jangaroo-maven-plugin@. You have to remove @jangaroo-lifecycle@ from your Maven POM and add @<extensions>true</extensions>@ to the @jangaroo-maven-plugin@.
* *Maven*: cleaned up Maven build process, especially configuration of (intermediate) output directories. Now, typical projects work with minimal configuration in pom.xml
* *Maven*: fix: unit tests of modules with custom @*.module.js@ forgot to add it to @jangaroo-application.js@
* *Maven*: fix: when there is no @joo/<artifactId>.module.js@, but a @joo/<groupId>.<artifactId>.classes.js@, PackageMojo now correctly creates one loading the complete generated module code in non-debug mode.

h3. Version 0.8.0

01/17/2011

* Revamped modular build process. Stay tuned for extensive documentation.
** target directory @scripts@ => @joo@
** custom JavaScript module code @scripts/jangaroo-module.js@ => @joo/<artifactId>.module.js@
** all modules' custom JavaScript code @scripts/jangaroo-modules.js@ => @joo/jangaroo-application.js@ (also includes Runtime bootstrap!)
** generated JavaScript module code @scripts/<artifactId>.js@ => @joo/<groupId>.<artifactId>.classes.js@
** simple switch to debug via appending @#joo.debug@ to the Web app URL
* *Compiler+Runtime:* exploit the now known inheritance hierarchy/depth to simplify private members in runtime. Compatibility after framework refactorings: when increasing dependency version number, you will rebuild your project, anyway.

h2. Version 0.7

h3. Version 0.7.12

11/18/2010

* change runtime compatibility check to accept the same runtime version only if the compiler version is the same or higher. This allows backwards-compatible extensions to the runtime API without having to increment runtime API version.
* implement getter and setter functions for IE 9 (different Syntax than FF & Co, following the new ECMA standard)

h3. Version 0.7.8

11/04/2010

* generate code for @x as Y@ expression: @as(x,Y)@, where @as@ is implemented as @is(x,Y) ? x : null@ 
* provide metadata / annotations at runtime
* default values for uninitialized fields. Only untyped fields should be initialized with @undefined@!
* add "local" classes, i.e. class declarations that can only be used inside the same file. These come after the package block and may not be public.

h3. Version 0.7.2
* anonymous function binding to @this@ through renaming it to @$this@ (a local variable copy of @this@) => one apply less, no more tampering with Function.prototype 
* get rid of @with@ statements around all class members 

h3. Version 0.7.1
* automatic method binding for all cases  (well, not really all cases, but we'd need for type inference)
* special treatment of built-in "Error" class: @Error("foo")@ always creates new object. Let runtime use special Error super constructor call. 
* do not blindly package src/main/joo-api, because compilation errors are detected late (only when using the API). solved by adding joo-api to the classpath, so that the module can use its own API.

h3. Version 0.7.0
* implement @finally@ correctly
