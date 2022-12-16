Scala2Java is developed on top of the excellent [ScalaMeta](https://scalameta.org/) library, which provides a convenient API for
parsing Scala programs into an AST. This AST is traversed by the tool and converted into equivalent Java code, as much as possible.  

At this point, the tool supports _syntactic_ translation only - so each file in a codebase must be translated separately into Java,
and the tool will not be able to utilize or infer _semantic_ information such as method definitions from other files.    
In the future I plan to utilize Scalameta's [SemanticDB](https://scalameta.org/docs/semanticdb/guide.html) feature, which should generate a more precise and comprehensive translation into Java code.
