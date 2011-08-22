The Ext AS to config class converter allows to generate config classes from ExtJS components written in old style AS (pre jangaroo 0.8.5 exml projects).

With Jangaroo 0.8.5 EXML component classes now have a typed constructor parameter that documents the config parameters of the component. So instead of documenting the config parameters by means of ASDoc annotations like `@cfg`, you now provide a separate configuration class that specifies the configuration interface of your component that provides a getter/setter pair for every config parameter. 

The `extas-2-cfg` commandline tool helps you to convert your Ext components. Of course, after running this tool you still have to make some manual changes, like removing the old annotations and checking if the type of the config class is correct.

h1. Usage of `extas-2-cfg`
The tool takes two commandline parameters, the root folder of the Jangaroo Maven module that you want to process and a mapping properties file.
This file describes the mapping of Maven module name to config class package. The config class package is the ActionScript package where all config classes of this module can be found. The mapping for all ExtJS components would be `ext3=ext.config`, saying that the maven dependency `ext3` has the config package `ext.config`. You should also add the mapping for your Maven module that your are about to convert.

After running the tool, you will find a new ActionScript package in your source folder of the converted Maven module. This new package is the config class package with all the config classes for your Ext As component classes.