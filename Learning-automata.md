# Learning automata

## Follow an input

After generating a graph, enter a test string and choose **Animate**. The playback controls in **Simulation & results** let you pause, move backward or forward, restart, and change speed. The explanation shows which character was consumed and why the input was accepted or rejected.

**Focus graph** fades unrelated paths and follows the active state. Turn it off to see the full graph. Acceptance requires the entire input to be consumed and the final state to be accepting.

## Follow the conversion

Open **Learn → Step-by-Step conversion**. The introduction breaks down the expression, then the stages cover the ε-NFA, conversion to a DFA, and DFA minimization. Models and layouts prepare in the background; stage navigation becomes available when preparation finishes.

In the ε-NFA stage, enter an input and choose **Start / Reset**. Step between symbol moves and ε-closure. A symbol move consumes one input character; an ε-transition does not. In **NFA to DFA**, select a DFA state to inspect its set of NFA states. In the minimization stage, inspect which original states are grouped together.

Each conversion stage has **Construction steps…**. Use Back and Next to replay recorded decisions. Thompson construction shows fragments being combined; their state names are local and may change when fragments are joined. Subset construction shows discovered state sets, and minimization shows successive partitions. These snapshot graphs are read-only.

Construction histories have recording limits. If a history is partial, the app shows a notice; the completed lesson graph is still available.

## Practice

Choose **Learn → Guided exercise: recognize a suffix** to predict which inputs match `(a|b)*abb`, check the explanations, and trace an input in the NFA. The built-in examples include accepted and rejected inputs for other expressions.

The green incoming arrow marks the start state. A double circle marks an accepting state. Dashed red arrows mark ε-transitions. Use the app's **Legend** for the full notation.
