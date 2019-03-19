This series of log entries shows what I worked on with the project over time, and what my thoughts were throughout.

**Feb 19th to Feb 21st **

In the beginning week, we discussed which programs we planned to use for the different parts of the project. Were using IntelliJ for coding the tests and main java code, mysql for the database and we considered using python for incorporating the library which reads the car registration plates. We decided against it and to do it in java as there was very little difference between the code, so no real beneficial reason to switch language for it.

**Feb 24th** 

I added some skeleton code for classes on the repository and familiarised myself with some of the original code which is in the repository aswell.

**Feb 26th to March 2nd** 

I started writing Junit tests for the CarData class and CarDataUtils. We just began learning about coding tests in the course, so testing in this project helped me understand it better since it was very practical. I was a bit unsure at the beginning when writing the tests and ended up making some mistakes but they were addressed and fixed since.

**March 4th **

I continued to add more Junit tests onto the repository and wrote some for the FrameUtils class and the CarDataUtils classes. I finished the test for generateCarData however the generateCarEstimate method was left unfinished for the time being since I needed frames to read in but had none in the repository at that point. It was a good chance to use the @Ignore feature in Junit. We switched to Junit 5 later using @Disable instead of @Ignore.

**March 10th **

I added a series of frames into an input folder for testing. The frames were of a car passing by going right. I used those frames as I was able to get the position of the x values of the car and hard code them in. Then if it passed we knew the code was good.

**March 11th to 14th **

I added in frames of a car going left as I realised I needed to test both directions since there were two different method to get the speed based on if the car was travelling left or right.
I renamed some of the tests and organised some of the files, so it was a little neater in the input file where all the frames are. I also completed the test for getting the speed of a car that was going left using 4 frames.
