# Getting started

## Install and run

AutomataViz requires Java 11 or newer. Download the bundled JAR from [GitHub Releases](https://github.com/AdhamAfis/AutomataViz/releases), open a terminal in the download folder, and run:

```sh
java -jar <downloaded-file>.jar
```

Replace `<downloaded-file>.jar` with the name of the file you downloaded. Run `java -version` to check your Java installation. If the command is not found, install a Java runtime and reopen the terminal.

## Try a graph

1. Enter `(a|b)*abb` in the expression field and choose **Visualize DFA**.
2. Enter `aabb` in the test string field and choose **Test**. It is accepted because it ends in `abb`.
3. Choose **Animate** to follow the input through the graph. The results area shows the current step and explains the outcome.
4. Try `abba`. It is rejected because the whole string does not end in `abb`.

Choose **Examples** to load other expressions and their sample inputs. **Help → Getting started** brings back the first-use hint.

## Move around the graph

Use the zoom buttons or Ctrl and the mouse wheel to zoom. Select **Pan** and drag, or use right-click or Alt-drag. The mouse wheel pans vertically; hold Shift to pan horizontally. **Reset** fits and centers the graph.

Use the DFA and NFA tabs to switch views, or choose **Compare NFA / DFA** to show them side by side. The DFA selector switches between the original and minimized DFA. You can resize the results area by dragging its divider.

Next: [Regex syntax and examples](Regex-syntax-and-examples) or [Learning automata](Learning-automata).
