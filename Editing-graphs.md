# Editing graphs

To reconnect a transition, turn off Pan mode, click the line to select it, and drag an endpoint handle onto another state. Symbols grouped on the same transition move together. The app rejects loose endpoints and conflicting DFA destinations.

Testing and animation use the edited model. The expression field updates in the background with an equivalent expression for the edited language. That expression may look different from the one you started with.

In the learning walkthrough, reconnecting a transition starts a custom experiment. The trace resets and explanations tied to the original conversion are disabled. Choose **Restore expression** to return to the original walkthrough. Construction snapshots themselves are read-only.

## Compare expressions

Choose **Regex alternatives** beside the graph or in a Learn graph stage. The dialog compares the shortest candidate found with a candidate selected for readability. Each result shows its character count and an exact language-equivalence check against the graph. You can copy a result or use it as the expression.

The search does not guarantee the globally shortest expression. Readability is a heuristic that favors shallower nesting and fewer alternative branches; both choices may be the same.

To inspect a compact transition label, double-click it or select it and press Enter. A label such as `[0-9, a-z]` consumes one character.
