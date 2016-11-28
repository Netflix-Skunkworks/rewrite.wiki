## Adding a field

Starting with a barebones class:

```java
class A {
}
```

Adding a field looks like this:

```java
Tr.CompilationUnit cu = parser.parse(a)
Tr.ClassDecl a = cu.getFirstClass();

cu.refactor()
	.addField(a, List.class, "list", "new ArrayList<>()")
	.addImport(java.util.ArrayList)
    .fix();
```

The class reference to `List.class` can be replaced with a fully qualified name `java.util.List`, and the initialization block is optional.

*Support for adding generic parameters is not yet included.*

The initialization block is inserted into the AST as raw source, so subsequent operations on the transformed AST will not recognize this expression as a `Tr.NewClass` and the `ArrayList` type will not be seen to be in use. This is also why it is wise to [add an import](https://github.com/Netflix/rewrite/wiki/Adding-and-Removing-Imports) on `ArrayList` in this case.

## Deleting a field

After the add field operation, our class will look like this:

```java
import java.util.ArrayList;
import java.util.List;

class A {
	private List list = new ArrayList<>();
}
```

We can effectively undo the operation with:

```java
a.deleteField(a.findFields("java.util.List")).fix();
```