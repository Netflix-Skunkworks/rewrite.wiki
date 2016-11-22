AST visitors, extending `AstVisitor<T>`, allow for event-based inspection of code, yielding a value `T` at the end of the tree traversal. All of rewrite's search and refactoring operations are implemented as `AstVisitor`'s and several other helper visitors pack with the library. Cursors are a representation of the path of a particular AST node relative to its containing nodes.

## An example visitor

Below is an example class that we will use to demonstrate a visitor that collects String literals.

```java
public class A {
	String s1 = "1";
	String s2 = "2";
}

class B {
	String sArr = new String[] { "3", "4" };
}
```

Here is the visitor:

```java
class AllStrings extends AstVisitor<List<String>> {
	public AllStrings() { super(Collections.emptyList()); }

    @Override
    public List<String> visitLiteral(Tr.Literal literal) {
        if(literal.getTypeTag() == TypeTag.String)
            return Collections.singletonList((String) literal.getValue());
        return super.visitLiteral(literal);
    }
}
```

To collect all Strings in the entire compilation unit (the whole source file), we can call visit on the `Tr.CompilationUnit`:

```java
Tr.CompilationUnit cu = parser.parse(cu);
new AllStrings().visit(cu); // returns list ["1", "2", "3", "4"]
```

Alternatively, we can visit a more targeted portion of the AST, such as a particular class:

```java
new AllStrings().visit(cu.getFirstClass()); // returns list ["1", "2"]
```

Visitors contain a `reduce(T t1, T t2)` method that governs how returns from the visits of various AST nodes are aggregated. The `AstVisitor<T>` base class provides some sensible defaults:

1. If `T` is an `Iterable`, `reduce` performs list concatenation
2. If `T` is `Boolean`,  `reduce` returns `t1 || t2`. Existence-style search visitors generally return `Boolean`.
3. Otherwise, `reduce` returns `t1` if not null and `t2` otherwise.

You are free to override `reduce` in your visitor to provide a custom aggregation strategy.

## Cursors

Cursors maintain the stack of AST nodes that led to a particular invocation of one of the `visit` methods inside an `AstVisitor`. Inside any `visit` method, you can access the current cursor by calling `cursor()`.



