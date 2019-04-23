The project uses a number of different software libraries, tools, and technologies. They are listed here:

## Java

Java was chosen as the main language for the project when I started it last year. I chose it because it's the language I'm the most comfortable using, however I believe it may have been a good choice, for a few reasons:

* Allows well structured, maintainable code
  * Especially important since the project is quite complex
* Many libraries and tools available (listed below)
* Relatively fast
  * For example, in comparison to Python, which may have struggled to keep up with the processing demands of the project
* Java is the language we've been taught the most of in our course

## Git

A version control system was obviously a must for the project (I won't get into why it's important), and Git is highly popular and very powerful. Includes features like branching, which have proven to be quite useful.

## GitHub

We're using GitHub for our repository, and are making use of features such as this wiki, GitHub issues to track issues, the built in kanban board, and more.

## Maven

We're using Apache Maven to manage dependencies for the project. Maven makes this easy, a lot easier than having to manage a folder of jars.

Maven is also useful in other ways, such as managing building the project's own jar file to put up on the Raspberry Pi.

## JUnit 5

We're using JUnit to develop the test cases for the project. It's a very powerful and popular testing tool, but the main reason we're using it is because we've been using it in college in our Software Testing module.

## IntelliJ IDEA

We have both agreed to use IntelliJ as our IDE for the project. IntelliJ is used a lot in the industry, and makes working with maven and JUnit very seamless.

## gPhoto2

gPhoto2 is a library used for digital photography. In the project, it's only use is to communicate to the DSLR camera over USB, capturing images and reading that image back into the program for processing.

## BoofCV

BoofCV is a real time computer vision library. It's use in the project is to compare frames that the Raspberry Pi camera module reads, to detect and highlight movement. This is used to see where moving cars are positioned in the frame.