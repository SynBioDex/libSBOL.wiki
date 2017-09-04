When you release a new libSBOL build, please:

1. Update the [`README.md`](https://github.com/SynBioDex/libSBOL/blob/master/README.md) to reflect the version number.
2. Create Windows and Mac OSX installers using the [scripts](https://github.com/SynBioDex/libSBOL/tree/master/installer). Make sure to update the version number of installers.
3. Create a [new release](https://github.com/SynBioDex/libSBOL/releases) with installers and necessary introductions. Be sure to bump version when there is a version number change.
4. Update Doxygen documentation. Be sure to bump version when there is a version number change. This can be done through [`Doxyfile`](https://github.com/SynBioDex/libSBOL/blob/master/manual/Doxyfile). Make sure that updated documents are pushed to `gh-pages` branch.
5. Update Python wrapper files, namely [`__init__.py`](https://github.com/SynBioDex/libSBOL/blob/master/wrapper/__init__.py).
6. Update [SBOL website](http://sbolstandard.org/). Be sure to bump version when there is a version number change.