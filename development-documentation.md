## Documentation
jsPlumb's documentation is maintained in the associated wiki on GitHub, which is at [git@github.com:sporritt/jsPlumb.wiki.git](git@github.com:sporritt/jsPlumb.wiki.git).

It is edited locally using Gollum (or by hand) as per the discussion on [this page](https://github.com/wicketstuff/core/wiki/Editing-Wiki-Locally). During development, all of the `Documentation` links in the demo pages point to `http://localhost:4567`, as this is the default port on which Gollum runs.

The jsPlumb build script converts all the markdown files into html and inserts them into a final template, copying everything into `build/doc`.

