## Building

jsPlumb consists of several scripts in development, which are concatenated together when it comes time to release.  You can run this yourself on the source - you just need [Ant](http://ant.apache.org/) (and of course Java) installed. 


### Building jsPlumb

In the main project directory, execute the following command:

    ant

This is equivalent to

    ant build
because `build` is the default task.    
    
The output is written into `./build`.  As soon as this has been run once, you will need to force the build if you run it again - see below.

##### Forcing a build

If you've been around jsPlumb a while, you may recall you used to have to force a build if the build had already been run.  I decided to do away with that.

### Building API Documentation

Should you need to, you can build the API documentation like this:

    ant docs
    
The output is written to `apidoc`.

### Building jsPlumb and API docs

This task will require the `force` parameter if the `build` directory already exists:

    ant build-all
    


