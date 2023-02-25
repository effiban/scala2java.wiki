## Overview
Scala and Java both have a rich ecosystem of frameworks. Many of these frameworks come in different 'flavors' per-language, supporting both Scala and Java among others.  
When translating code of a typical project from Scala to Java, the basic support provided by the tool will not be enough to handle such frameworks - which can have custom types, annotations, and more. On the other hand, trying to incorporate all of these in the core tool is obviously impractical.  
To resolve this, Scala2Java provides an SPI for dynamic _extensions_ (plugins) - that can be added to the tool at runtime.  
The extension SPI includes hooks that can be implemented to override / enhance the way certain language elements are translated into Java.

## Creating a new extension
To create a new extension, follow these steps:
1. Create a Scala library project with a dependency on the Scala2Java SPI artifact:  
  Group: **io.github.effiban**  
  Artifact: **scala2java-spi_2.13**  
1. Implement [Scala2JavaExtension](https://github.com/effiban/scala2java/blob/master/scala2java-spi/src/main/scala/io/github/effiban/scala2java/spi/Scala2JavaExtension.scala) (see the ScalaDoc in there for more details).  
NOTE that the implementation **must be a Scala class** - Scala objects are not discoverable by the framework (see next step) 
1. Make your implementation _discoverable_ by a [ServiceLoader](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/ServiceLoader.html).  
There are several ways to do this (explained in  the link).  
One way is to add a file to the `META-INF/services` folder to your project jar, as follows:
    - File name is the fully-qualified name of the extension interface, which is: `io.github.effiban.scala2java.spi.Scala2JavaExtension`
    - File conmtains a single line with the fully-qualified name of your implementation class
1. Create and publish the project jar

## Testing an extension
To test your new extension - you can simply deploy and run it as explained in the next section.  
However, during development you will (hopefully) want to write self-contained tests of the extension.  
To facilitate this, Scala2Java provides the following test utilities artifact which can be added to the test dependencies of your project:
  - Group: **io.github.effiban**  
  - Artifact: **scala2java-test-utils_2.13**  

The utilities include:
  - Custom Mockito and ScalaTest matchers for working with ScalaMeta objects
  - An [IntegrationTestRunner](https://github.com/effiban/scala2java/blob/master/scala2java-test-utils/src/main/scala/io/github/effiban/scala2java/test/utils/integration/runner/IntegrationTestRunner.scala), which lets you easily create a large number of end-to-end tests for the various scenarios you may need.  The runner will automatically invoke the tool and all you have to do is prepare the test data (see the ScalaDoc there for more details).

## Deploying an extension
To deploy an extension (whether created by you or someone else), all you have to do is add it as a runtime dependency!  
Referring to the [Usage Guide](https://github.com/effiban/scala2java/wiki/Usage-Guide), you can do it as follows:
  - If you choose [Option 1 - CLI](https://github.com/effiban/scala2java/wiki/Usage-Guide#option-1---cli-tool):
    - Download the extension jar (unless it's yours and you have a local copy)
    - The prefix of the original command (everything before the scala files) should change to this:  
 `java -cp scala2java-core_2.13-<version>-all.jar:<path_to_extension_jar> io.github.effiban.scala2java.core.Scala2JavaRunner`  
(where: _path_to_extension_jar_ is the full path to the location of the downloaded extension jar).
  - If you choose [Option 2 - SDK](https://github.com/effiban/scala2java/wiki/Usage-Guide#option-2---sdk-currently-supports-only-one-file-at-a-time) - simply add it as a runtime dependency to your project.

## Activating an extension
Once an extension has been deployed, it will be activated automatically for any file which contains `Term.Select`-s (qualified names) satisfying the condition provided by `Scala2JavaExtension.shouldBeAppliedIfContains()`.  
There might be some cases where you will want to force the activation of an extension, even if the condition is not met.  
This could happen for example if you have a class implementing a trait, and all of the qualified names recognized by the extension are in that trait - so there is nothing left in the class for the extension to recognize and it will not be automatically applied.  
To overcome this, you can **force** the extension to be applied by setting the system property **Scala2JavaForcedExtensions** to the class name of the extension you wish to apply. You can provide the fully-qualified name of the extension class, or any substring of it.  
To force multiple extensions - place all of the names in the property, comma-separated.

## Working with multiple extensions
Scala2Java can support any number of extensions deployed at the same time. All extensions will be applied, in encounter order, to all relevant language elements.  
**Warning**: The tool does not perform any validations that extensions "play" nicely with each other. If you run the tool with multiple extensions, and they try to manipulate the same language elements - you may get unexpected/unpredictable results.  
Please be aware and make sure you understand the consequences of combining extensions!


## Known Extensions
- [Mockito Extension](https://github.com/effiban/scala2javaext-mockito)
- [ScalaTest Extension](https://github.com/effiban/scala2javaext-scalatest)
