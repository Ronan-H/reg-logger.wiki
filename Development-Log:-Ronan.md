This series of log entries shows what I worked on with the project over time, and what my thoughts were throughout.

**Feb 19th to Feb 21st:**

Added the original project code to the repo. Set up the IntelliJ project files. We chose to use Maven to help make managing any necessary dependencies and building the project JAR files as easy as possible.

IntelliJ was chosen over Eclipse as the IDE of choice for the project. After some research it seems to have better integration with Maven and JUnit, and is a more powerful IDE overall.

Designed the class and methods structure, trying to adhere to OO principles, to make unit testing easy, and hopefully to be much better designed than the structure of the old project code

**Feb 25th:**

Added the FrameTimeMangager class, with code refactored in from the old project, and unit tests to serve as an example for the remaining unit tests for the project.

**Feb 26th to Mar 2nd:**

Added more code skeletons, with unit test instructions.

**Mar 4th:**

Began refactoring in code into the previously made skeletons. The unit tests were very helpful here, ensuring that the code was refactored properly, and that the old code actually worked in the first place.

**Mar 6th:**

Some test cases had to be adjusted, as the format of the images read in did not match the format of the images that would in the future be read in from the PiCamFrameStreamer class.

This raised the question of how a person developing unit tests with the test-driven development process (ie. tests written before the code that's supposed to pass the tests) knows that his tests work correctly. If a unit test case has bugs, it may cause confusion when the test case later fails despite the code being tested working correctly.

**Mar 10th:**

Continued adding CarData related code. Wrote CarEstimate.generateCarEstimate from scratch because the old project code was too messy to refactor.

Made use of git branches: began the above work in college on my netbook, created a branch "ronan-unfinished-work" to push to so I could continue working at home on my desktop, leaving the master branch free of broken and unfinished code. Git branches proved to be very useful and straightforward to use.

**Mar 11th:**

Continued to refactor old code and fix bugs as Tommey continued to develop the corresponding unit tests.

Some more confusion was caused when unit tests presented bugs. However at least when the tests pass, we could have confidence that the code works correctly, and we would know if any changes we make to the code later on, break it.

Added in more code from the old project, this time postponing adding corresponding unit tests as we'd like to get the whole project up and running first.

**Mar 12th:**

Fixed a bug exposed by a unit test, again showing the usefulness of having unit tests.

On another branch testing-tools, added a frame overlay tool to give visual feedback of how well the code is running. Since it's impractical to automatically test some things (ie. the algorithm we'll have to write in the future that gives a good estimate of where the car's registration plate is), I hope we can develop manual testing tools to measure the performance of these things.

**Mar 16th:**

Began writing this development log, as the project is lacking in this type of material (all log entries above were written today, future logs should be written ASAP).

**Mar 17th and 18th:**

Did a lot of work, moving towards getting the project up and running.

Filled out the main loop of the program, using a single thread with wait/notify. The old project code spawned a new thread on every frame. Spawning 25 threads every second seemed inefficient, so hopefully this is a much better approach.

Continued refactoring in and tweaking old code to get things up and running. Finally was able to run the program on the Raspberry Pi, saving frames that had movement in them.

On the topic of **remote deployment**, it seems to me that building the project with maven, transferring the jar over SFTP, and running it over SSH works just fine. We can always write a script to automate this more later if needed.

Completely rewrote the noise removal code, using Deques instead of traditional recursion, solving the StackOverflowError issue (also made use of Github issues for this).

Began documenting the code by writing Javadoc and comments for the FrameUtils class. I think we need to decide on how many line comments there should be; perhaps we should only use line comments to clarify confusing/complicated code?

-> *Clarified on 20th March:* The above is fine, ie. every single line doesn't need a comment explaining it. Obvious code doesn't need to be commented, and also one comment can help explain multiple lines of code at once.

**Mar 19th and 20th:**

Adjusted the above mentioned noise removal code to use arrays instead of Deques, essentially doing the same thing the Deques did, but with some advantages...

* push() and pop() replaced with array operations
  * Note that both the methods above involve calling *further* methods, addFirst() and removeFirst(), both of which perform several operations to ensure that, for example, popping an empty Deque doesn't throw a vague error
* No need for ArrayDeque's underlying dynamic resizing, which is relatively expensive

And some disadvantages...

* Mostly, the code is harder to understand

I believe this new algorithm uses more memory for frames with less noise, but less memory for frames with more noise. However, the memory usage for either algorithm isn't too significant.

The new algorithm is several times faster than the old one. Perhaps we could write a wiki page explaining why we believe that efficiency is key for the project.

**Mar 22nd:**

Removed frame scaling. The old project code streamed images in a higher resolution, before scaling them down (we had it set to 60%) to process them. I think the idea was to counteract the JPEG compression from using MJPEG, and maybe a couple of other small reasons, but ultimately I decided it's better to remove scaling to simplify the code, and improve performance. (Frames are now just streamed at a lower resolution to begin with)

Created a simple manual test for noise removal, to ensure the changes made to the noise removal algorithm (mentioned above) didn't stop it from functioning correctly. This is one of those cases where I thought a manual test makes more sense than an automated test, it's easier to see at a glance that the right amount of noise has been removed, creating an automated test for this would be cumbersome.

**Mar 25th to Mar 28th:**

Continued pushing to get the project up and running as early as possible.

Added in old shadow removal code (effectively a heuristic algorithm to help get a better estimate of where the car's registration plate actually is in the image). Decided this is probably fine instead of something more complicated, contrary to [issue #2](https://github.com/Ronan-H/reg-logger/issues/2)

Added the remote camera code, again refactoring as I was going along as with how the rest of the old project code was added in.

Added the reg_logging subpackage with classes relating to logging car passes, either to disk (CarPassFileSystem) or to a database (CarPassDatabase), both of which implement the CarPassLogger interface to allow easy switching between the two.

At this point the system functions, and will capture any cars going past and log the pass details to disk.

**Apr 6th:**

Tommey wrote the code for CarPassDatabase today while I tried to adjust some variables to get the system working well enough to make a video for the presentation. For some reason, the capture wait time accuracy seemed to have gotten much worse with whatever changes were made in the last few days, since it was working pretty well before.

I wrote about these issues on another wiki page, [[here|The-latencies-involved-in-using-libgphoto2]].

We ran out of sunlight before I could fix the accuracy so we didn't get a change to make the video.

**Apr 9th to Apr 11th:**

Still making adjustments to improve the capture accuracy, talked about what I did to fix it [[here|The-latencies-involved-in-using-libgphoto2]].

[This issue](https://github.com/Ronan-H/reg-logger/issues/5) has proved to be more of an issue than previously thought, with frames being read in before the previous frame finished processing pretty frequently.