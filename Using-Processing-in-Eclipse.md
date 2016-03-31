In order to use the Processing library to create our graphics while coding in eclipse, we need to do a couple things. The first thing we need to do is import the Processing core as a library for our project, and the second is set up our client class to take into consideration some or the processes (pun intended) that the Processing IDE does for us in the background.

### Create a new Project

First create a new project. It just needs to be a regular Java Project. 

*File > New > Java Project*  

Let's name it '**Hello Processing**'. Leave all the default settings and click *Finish*.

Next, create a new class.

*File > New > Class*

Let's name it '*UsingProcessing*'. You can choose to **include public static void main**.

![Creating a new Class](https://lh6.googleusercontent.com/g-96GDmlwXcrgt4RD1bnEtQ4Tnix5MNctJrhxAf5ssKOJxzO-nevUqAxrCfoX4r7GtTdT6qgWO_irn9uwncQcXqZdoAyPnZmfWH4JKaVgCMDp9f5sPnBfX1eHwDU_KTbUsiaZ5wK)

We should now have a new class that probably looks like this:
```
public class UsingProcessing {

	public static void main(String[] args) {
		// TODO Auto-generated method stub

	}

}
```
Now that we have our project and client class ready to go, we need to get the Processing core as a library.

###The idea of Libraries
One of the most important aspects of Java (or nearly any programming environment) is the idea of a **Library**. A Library is a collection of code that performs related tasks. They can be one class, or many. Some Libraries are so powerful and robust that they can almost be considered a "Language" themselves. When you combine the Processing library with the Processing IDE, you end up with something that most people refer to as the Processing 'Language', but *technically*, at it's heart, it's a collection of Java code.

To make it work, the Processing IDE does a lot of stuff for us in the background 'Java' environment in order to make it really easy for us as programmers to create sketches. However, to make full use of all the Java awesomeness at our disposal, it's helpful to use a more robust IDE, which is why we are jumping into Eclipse. So let's get Eclipse to use Processing as a Library.

###Import the Processing Core
In order for Eclipse to see the code that makes up Processing, we need to import it into our project.

*File > Import > General > File System* 

Click next. On Windows, click "Browse..." and select the Processing jar files inside PATH_TO_PROCESSING/core/library/. On OS X, do not use the "Browse..." button. Instead, use the "From directory:" field to manually enter the path to Processing's jar files, which is typically /Applications/Processing 3.app/Contents/Java/core/library/. At minimum, select the "core.jar" file inside the "library" folder.

![Importing the Processing Core](https://lh3.googleusercontent.com/WNEgH6J2tmGGaJLPu7447zguphMPAs9VnPWNPWHTT_scwXQOOZbVMvduqLKZhpmhc4fO3ohTe9657QMsGhKHmIOFJp-ua4K4c6l_BiE4vjLto_Zo2wWgDRrDyvbdg1vDEqbVjjxM) 

A .jar file is a compiled collection of Java code. The core.jar is the core of the Processing libraries, it has all the code that does the normal stuff that we are used to in Processing, like drawing shapes. Once we have it, we can make use of all the normal processing commands that are found on the [reference page](https://processing.org/reference/).

Click Finish. If you look at the Package Explorer, you'll notice that there is a new file in our project, called 'core.jar'.

![A new file in our project!](https://lh3.googleusercontent.com/vI2NXJ8QcKdKB4tWRgKouCwKh5SatSCsleNhGFTB60cfoc-N61J6_zTTQKoIz79YFsbxeNqHO0tDael2HFpRYT6yJVJqW21DcaN6t9yxJUwGU_NANCrHe2bJ6cOsTqyCF8PpjiI1)



