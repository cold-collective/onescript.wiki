## Script Loading
Script loading happens in 3 major steps:
- Parsing
- Composition
- Execution

### Parsing
When a script is loaded, the source has to be converted ('parsed') into a
form which is structurally understandable by the composer, loader and compiler.  

This process starts with "lexing" (lexical analysis), which converts the string input
into an ordered stream of tokens. If I, for example, provide the lexer with the following
source string:
```
// this will be excluded by the lexer
5 * ("hello" - abc)
```
That will be lexed into a stream of tokens like the following:
```
literalNumber(5) operator(mul) leftParen literalString(hello) operator(sub) identifier(abc) rightParen
```
Since this has eleminated whitespace and simplified the string into only the important parts
with the important data, it is now much easier to parse into an abstract syntax tree.

An expression consists of a structure of nodes:
```
5 * ("hello" - abc)
```
Would result in:
```
   *
  / \
 5   -
    / \
   "" abc
```
As you can see, this has determined the structure of the expression, with correct operator
priority.
This can be evaluated as-is for simple expressions (which is used for `OneRuntime#evalSimple`), 
but that is not sufficient for full scripts due to the more complex declarations 
and definitions permitted.

## Composition
Composition is the process of classifying and parsing the parsed script source 
into a series of definitions and blocks. It will extract class definitions, methods,
fields and code blocks.

For example:
```java
/* Will be classified as a script meta statements
   Script meta statements are stored in the loaded script. */ 
package a.b.c;

/* Will also be classified as script meta statements */
import "MyScript.os"; /* Importing scripts imports the script class directly. */
/* Basically the same as:
 let script = loadAndRunScript("MyScript.os");
 importClass(script.getScriptClass());
*/
import one.runtime.OneRuntime;

/* Classified as script root code statements
   These will be put in the static initializer of the JVM Script$ class created. */
println("Hello, World!");

/* Classified as a script root function
   These symbols will be put in the JVM Script$ class created. */
func hello(name as string) string {
    return "Hello, " + name + "!";
}

/* Classified as a package class declaration
   This class will be located at the scripts specified package (a.b.c) 
   Everything inside is classified as part of the class. */
pub class MyClass {

    private static final INSTANCE as this;

		       /* this can be used as a type parameter */
    pub static func get() this {
	return INSTANCE;
    }

    private myField as string = "Hey Guys!";

    pub this(myField as string) {
	this.myField = myField;
    }

}
```

A pseudo-code Java definition of this script loaded would be:
```java
/* Structure */
a.b.c
 - Script$MyScript
 - MyClass

// Script$MyScript //
public static void script$run(OneRuntime runtime) {
    one.lang.OneSystem.println("Hello, World!");
}

public static String hello(String name) {
    return "Hello, " + name + "!";
}

// MyClass //
class MyClass {
    public static final MyClass INSTANCE;

    public static MyClass get() {
        return INSTANCE;
    }

    public String myField = "Hey Guys!";

    public MyClass(String myField) {
    	this.myField = myField;
    }
}

```