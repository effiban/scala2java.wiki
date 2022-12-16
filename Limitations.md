Scala2Java has various limitations that are explained below:

### Scala advanced features
Scala has some advanced features that have no analog in Java. Either these features cannot be translated to Java based on syntax alone, 
or else they require a major rewrite that is quite complex.  Therefore these features are not supported by the tool, and instead it will generate comments in the generated code accordingly.    
Examples:
  - Implicit definitions
  - Imports inside a class/method
  - Named parameters and method arguments
  - Advanced pattern matching (Java 17 'switch' cases still have very limited capabilities)  

### Scala Standard library types
The Scala Standard Library has many built-in types and methods that need to be translated into the Java equivalent such as `Option`, `Future`, collection types, etc.  
At this time the tool provides basic support for some of these, while others will be written in the Java code as-is.  
Improvements in this area are planned for the future.  

### Semantic Data
As explained in [Technical Details](https://github.com/effiban/scala2java/wiki/Technical-Details), the tool currently does not have access to semantic information, so it cannot process more than one file at a time.    
It will not be able to validate and infer types of symbols created in different files, and even some of the symbols in the same file. 
For such cases comments will be generated in the Java code with hints regarding the missing values/types.