*The aim of this page is to collect information that would be useful for developers trying out and working on glue-jupyter as part of the STScI DADF sprints.*

### Background

[glue-jupyter](https://github.com/glue-viz/glue-jupyter) is a package that builds on top of the [glue](https://github.com/glue-viz/glue) package (also referred to as glue-core, in particular on PyPI and in conda). The glue-core package contains all the GUI-independent code for glue, as well as the Qt front-end code. Any code in the core package that is not inside a ``qt/`` sub-folder should be re-usable for e.g. glue-jupyter and other front-ends.

The documentation for glue-jupyter can be found at http://glueviz.org/glue-jupyter/, although some of the documentation for the core package (http://docs.glueviz.org) is also relevant, in particular the tutorial on data objects, and the pages on the linking framework and the event handling. There are links to these in the glue-jupyter docs, under a page called [**Notes for Developers**](http://glueviz.org/glue-jupyter/developer_notes.html).

**Important:** the docs attempt to document how things are, not how things should be! We can still work on improving the API to make things as intuitive as possible.

Pull requests to improve/clarify the documentation and/or add functionality/fix bugs are very welcome, and please also feel free to open issues if anything is unclear!

### Known issues

Known issues/bugs can be found in the issue tracker labelled using [**Bug**](https://github.com/glue-viz/glue-jupyter/issues?q=is%3Aissue+is%3Aopen+label%3Abug). If you run into an issue that isn't listed there, please open a new issue!
