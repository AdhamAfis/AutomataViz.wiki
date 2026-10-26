# Building and contributing

Install Java 11 or newer and Maven, then run these commands from the repository root:

```sh
mvn clean package
java -jar target/AutomataViz-1.2.0-jar-with-dependencies.jar
```

The JAR name contains the project version. If you build a later version, use the filename produced in `target`.

For contribution guidelines and required checks, read [CONTRIBUTING.md](https://github.com/AdhamAfis/AutomataViz/blob/main/CONTRIBUTING.md). The [testing guide](https://github.com/AdhamAfis/AutomataViz/blob/main/docs/TESTING.md) lists the algorithm and Swing checks; the Swing checks need a desktop session.

Report problems through [GitHub Issues](https://github.com/AdhamAfis/AutomataViz/issues). Include the expression, test input, steps to reproduce, and what you expected to happen. For security reports, follow the [security policy](https://github.com/AdhamAfis/AutomataViz/blob/main/SECURITY.md).
