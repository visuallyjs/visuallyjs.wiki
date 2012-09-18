jsPlumb consists of several scripts in development, which are concatenated together when it comes time to release.  You can run this yourself on the source - you just need Ant (and of course Java) installed.

### Running a build

To build, for example, 1.3.15:

ant -Dversion=1.3.15-RC1

The output is written into `build\1.3.15`.  As soon as this has been run once, you will need to force the build if you run it again - see below.

### Forcing a build

ant -Dversion=1.3.15-RC1 -Dforce=true
