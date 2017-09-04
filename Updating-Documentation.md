The details of [libSBOL documentation](https://synbiodex.github.io/libSBOL/index.html) can be updated through changing the contents of [manual](https://github.com/SynBioDex/libSBOL/tree/master/manual). The document settings can be configured through [`Doxyfile`](https://github.com/SynBioDex/libSBOL/blob/master/manual/Doxyfile).

It is possible to build documentation when compiling the library by setting `SBOL_BUILD_MANUAL` in CMake, but one can also manually build documentation using [Doxygen](https://www.stack.nl/~dimitri/doxygen/). To do so, simply go to the folder `Doxyfile` is located at, and run:

`doxygen`

in command prompt/terminal. The output will be stored under `_build` directory.

To update the document, changes must be pushed to [`gh-pages`](https://github.com/SynBioDex/libSBOL/tree/gh-pages) branch. Simply copy over the new version of the document and commit/push the changes.