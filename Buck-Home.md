Welcome to the buck wiki!Buck is a build system for Android that encourages the creation of small, reusable modules consisting of code and resources. Because Android applications are predominantly written in Java, Buck also functions as a Java build system.

Buck can help you speed up your Android builds. Buck builds independent artifacts in parallel to take advantage of multiple cores. Further, it reduces incremental build times by keeping track of unchanged modules so that the minimal set of modules is rebuilt.

You can introduce ad-hoc build steps for building artifacts that are not supported out-of-the-box using the standard Ant build scripts for Android, and you can keep the logic for generating build rules in the build system instead of requiring a separate system to generate build files.

Buck also lets you generate code-coverage metrics for your unit tests, and generate an IntelliJ project based on your build rules. This makes Buck ideal for both local development builds in an IDE as well as headless builds on a continuous integration machine.

Speed is the primary focus for Buck. At Facebook, we found Buck to be more than twice as fast as Ant, and we are continuing to make it even faster.
