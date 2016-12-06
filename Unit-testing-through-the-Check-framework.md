# Requirements
* The [Check](https://libcheck.github.io/check/) unit testing framework: [installation instructions](https://libcheck.github.io/check/web/install.html)
* *make* for build management
* the *gcc* compiler
* *libtool* for library support scripting
* *pkg-config* that facilitates compilation 
* the [automake](https://www.gnu.org/software/automake/manual/automake.html) programming tool for automating a build process.

In debian systems these can all be installed with the one-liner:
```bash
sudo apt-get install check make automake gcc libtool pkg-config
```

# Unit test environment preparation
```Makefile
make setup-test-negotiate
```

# Unit test execution
```Makefile
make test-negotiate
```

# How to add unit tests
* [Tutorial](https://libcheck.github.io/check/doc/check_html/check_3.html#Tutorial) on the use of the Check unit testing framework
* [Existing dgsh unit tests](https://github.com/dspinellis/dgsh/blob/master/test/negotiate/tests/check_negotiate.c)