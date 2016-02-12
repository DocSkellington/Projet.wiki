# Installing
See [Download page](http://ant.apache.org/bindownload.cgi) and [the Manual](http://ant.apache.org/manual/index.html) (+ Google if any trouble).

# Creating a ant file
* The file must be a .xml file (let's call it build.xml).
* The file must start with the <project> tag.
* Each target must have its own <target> tag.

# Organizing files
* The source files must be under src directory (./src)
* The class file will be under ./build/classes/

# Targets
We must have 4 targets:

1. Clean : Delete the build directory (completely... I mean, EVERYTHING inside this directory will be erased. Got it memorized ?).
2. Build : Generate a .class file for each .java file
3. Run : Launch the application by calling the class with the main function (must be defined by ourself!).
4. Test : Launch the tests we must provide.

# How to use Ant
1. Open your command prompt
2. Go to the directory with the build.xml file
3. Type: `ant clean` (to be sure), `ant build` and `ant run`

# Example
In the "Divers" branch, there is a "ant" folder with a few files.

And that's it!