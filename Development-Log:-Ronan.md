This series of log entries shows what I worked on with the project over time, and what my thoughts were throughout.

**Feb 19th to Feb 21st:**

Added the original project code to the repo. Set up the IntelliJ project files. We chose to use Maven to help make managing any necessary dependencies and building the project JAR files as easy as possible.

IntelliJ was chosen over Eclipse as the IDE of choice for the project. After some research it seems to have better integration with Maven and JUnit, and is a more powerful IDE overall.

Designed the class and methods structure, trying to adhere to OO principles, to make unit testing easy, and hopefully to be much better designed than the structure of the old project code

**Feb 25th**

Added the FrameTimeMangager class, with code refactored in from the old project, and unit tests to serve as an example for the remaining unit tests for the project.

**Feb 26th to Mar 2nd**

Added more code skeletons, with unit test instructions.

**Mar 4th**

Began refactoring in code into the previously made skeletons. The unit tests were very helpful here, ensuring that the code was refactored properly, and that the old code actually worked in the first place.

**Mar 6th**

Some test cases had to be adjusted, as the format of the images read in did not match the format of the images that would in the future be read in from the PiCamFrameStreamer class.

This raised the question of how a person developing unit tests with the test-driven development process (ie. tests written before the code that's supposed to pass the tests) knows that his tests work correctly. If a unit test case has bugs, it may cause confusion when the test case later fails despite the code being tested working correctly.

**Mar 10th**

Continued adding CarData related code. Wrote CarEstimate.generateCarEstimate from scratch because the old project code was too messy to refactor.

Made use of git branches: began the above work in college on my netbook, created a branch "ronan-unfinished-work" to push to so I could continue working at home on my desktop, leaving the master branch free of broken and unfinished code. Git branches proved to be very useful and straightforward to use.

**Mar 11**

Continued to refactor old code and fix bugs as Tommey continued to develop the corresponding unit tests.

Some more confusion was caused when unit tests presented bugs. However at least when the tests pass, we could have confidence that the code works correctly, and we would know if any changes we make to the code later on, break it.

Added in more code from the old project, this time postponing adding corresponding unit tests as we'd like to get the whole project up and running first.

**Mar 12**

Fixed a bug exposed by a unit test, again showing the usefulness of having unit tests.

On another branch testing-tools, added a frame overlay tool to give visual feedback of how well the code is running. Since it's impractical to automatically test some things (ie. the algorithm we'll have to write in the future that gives a good estimate of where the car's registration plate is), I hope we can develop manual testing tools to measure the performance of these things.

**Mar 16**

Began writing this development log, as the project is lacking in this type of material (all log entries above were written today, future logs should be written ASAP).