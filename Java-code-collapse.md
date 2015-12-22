This is an attempt to create alternative view on Java code by hiding "non-essential" details.
In particular:
- semicolons
- comments and javadocs
- method annotations, modifiers and "throws" block
- types for parameters and local variable (this is a bit controversial, but the idea is that with good variable names you can understand what is going on anyway)
- show test names as words separated by spaces

![](https://github.com/dkandalov/live-plugin/wiki/java-code-collapse.gif)

Implementation is based on text collapse API in IntelliJ so there is no modification of code.

You can find source code [in this gist](https://gist.github.com/dkandalov/708664109a37c3c0ff15).
(See also [symbolize keywords mini-plugin](https://gist.github.com/dkandalov/5553999).)