## Expressions

Expressions can be declared using "_lambda syntax_" only and although they seem very similar to anonymous methods declared in the same fashion, they are **very** different "_animals_".

Expression trees represent code in a tree-like data structure, each node being an instance of an `Expression` subclass. Such artifacts can be walked-through (visited) for different purposes: translation, reading code information, meta-programming,...

Some expressions (lambda expressions) can be converted into delegates in order to be executed, by invoking the `.Compile()` method.

```csharp
Func<char, string> anonymousMethodDelegate = delegate (char c) { return $"delegate: {c}";};
Func<char, string> lambdaDelegate = c => $"lambda: {c}";

// expressions can only be built using lambda syntax
Expression<Func<char, string>> expression = c => $"expression: {c}";

anonymousMethodDelegate.Dump("anonymous method");
lambdaDelegate.Dump("lambda delegate");

expression.Dump("expression");

Expression<Func<string, bool>> f = s => s.Length < 5;
f.Body.Type.Dump("return type");
f.Body.NodeType.Dump("<");
(f.Body as BinaryExpression).Left.Dump("Length property accessor");
((f.Body as BinaryExpression).Left as MemberExpression).Member.Name.Dump("Property Name");
(f.Body as BinaryExpression).Right.Dump("5");

f.Dump("binary expression");
```