# Requirements
* The [Check](https://libcheck.github.io/check/) unit testing framework: [installation instructions](https://libcheck.github.io/check/web/install.html)
* The [Automake](https://www.gnu.org/software/automake/manual/automake.html) programming tool for automating a build process.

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
* [Existing sgsh unit tests](https://github.com/dspinellis/sgsh/blob/NG/test/negotiate/tests/check_negotiate.c)