A large focus going forward is to increase the automated test coverage for the system. This is vital for the system to ever be production ready.

### Running the tests
Tests are run through the command line `php app/tests/run.php USER` where `USER` is the user ID to use to run the tests.

If all tests are run you should be left with a working blog, if an error occurs during running the tests then the test will halt.

### Creating tests (notes)
The test process that starts with creating a new blog (see: app/tests/CreateBlogTest.php) this simply creates a new blog. The rest of the tests are run through the **runTests** hook, to which modules can implement their own test functions.

Each test should be placed under the src/tests directory of the module and extend the `rbwebdesigns\blogcms\tests\TestResult` class which set up a fake request and response objects for you to use in the test. The code to run the test should be added to a public run method and `print` details of test failure/ success.

The only data that each module can rely on is a pre-created blog, it is then down to each module to provide a series of tests that handle their own data dependencies.