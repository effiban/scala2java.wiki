The tool receives one or more Scala source files and translates them one by one to Java.  
The output can either be printed to the console or save to a given directory.  
In the second case, each Scala file will be translated into a corresponding file with the same name and a **.java** suffix

There are currently two options for running the tool, as a CLI and as an SDK. 
In the future I plan to add an IntelliJ plugin as well.  

## Option 1 - CLI tool

1. Download the executable jar which is the one with the **-all** suffix 
1. To generate output to the console:  
   ```java -jar scala2java_2.13-core-<version>-all.jar MyClass1.scala MyClass2.scala```  
1. To generate output to a directory:  
   ```java -jar scala2java_2.13-core-<version>-all.jar --outDir=myDir  MyClass.scala MyClass2.scala```

## Option 2 - SDK _(currently supports only one file at a time)_

1. Add the scala2java dependency to your project

2. To generate output to the console (Scala example)
   ```scala
   import io.github.effiban.scala2java.Scala2JavaTranslator.translate
   import java.nio.file.Path

   class Translator {
       def doTranslate(): Unit = {
           val scalaPath = Path.of("myRootDir", "mypackage", "MyClass.scala")
           translate(scalaPath)
       }
   }
   ```
3. To generate output to a directory (Scala example)
   ```scala
   import io.github.effiban.scala2java.Scala2JavaTranslator.translate
   import java.nio.file.Path

   class Translator {
       def doTranslate(): Unit = {
           val scalaPath = Path.of("myScalaRoot", "mypackage", "MyClass.scala")
           val javaOutputDir = Path.of("myJavaRoot", "mypackage")
           translate(scalaPath, Some(javaOuptutDir))
       }
   }
   ```
