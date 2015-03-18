# Building from Source

Build dependencies are given in the [README](/epicsdeb/carchivetools/blob/master/README.md#requirements).
A list of Debian packages may be found in [debian/control](/epicsdeb/carchivetools/blob/master/debian/control#L5).

Installation is done with a standard distutils [setup.py](/epicsdeb/carchivetools/blob/master/setup.py).

    $ python setup.py install ...arguments...

An in place build suitible for developers is done with

    $ python setup.py build_protobuf -i
    $ python setup.py build_ext -i
    $ ./arget -h
