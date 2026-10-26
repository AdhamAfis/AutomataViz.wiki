# Regex syntax and examples

AutomataViz matches the whole input string. Its expression language is intended for learning finite automata, so it does not support every feature found in programming-language regex engines.

| Syntax | Meaning | Example |
| --- | --- | --- |
| `ab` | Concatenation: match `a`, then `b` | `ab` |
| `a|b` | Alternation: match either option | `(a|b)*abb` |
| `*` | Repeat the preceding expression zero or more times | `a*` |
| `+` | Repeat one or more times | `a+` |
| `?` | Make the preceding expression optional | `a?` |
| `(...)` | Group an expression | `a(b|c)*` |
| `[ab]` or `[a-z]` | Match one character from a class or range | `[ab]*abb` |
| `.` | Match one printable ASCII character | `a.b` |

`(a|b)*abb` and `[ab]*abb` describe the same language: strings over `a` and `b` that end in `abb`. A character class consumes one character; the `*` after it allows any number of those characters.

Try `a(b|c)*` with `a`, `ab`, and `acbc`. The `a` is required, and the group after it can repeat or be skipped.

For a simplified email example, try `[a-z]+@[a-z]+\.(com|org|net)` with `adham@gmail.com`. The escaped dot matches a literal dot. This is a teaching example, not a complete email validator; it excludes many valid addresses.

## Limits

Wildcards and negated classes cover printable ASCII. Use `[0-9]` instead of `\d`. Anchors, counted repetitions, shorthand escapes, lookarounds, and special groups are unsupported.

The app limits an expression to 2,000 characters, 64 nested groups, and 4,096 discovered DFA subsets. For a clearer construction walkthrough, start with a smaller expression.

See the [user guide](https://github.com/AdhamAfis/AutomataViz/blob/main/docs/USAGE.md) for more details.
