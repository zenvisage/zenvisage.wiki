# Running Tests

Zenvisage runs a series of test suites to ensure the correctness of the functionalities. Zenvisage's test suite includes Protractor for end-to-end testing and JUnit test for the Java backend code. The status of the latest build in Travis CI can be seen [here](https://travis-ci.org/zenvisage/zenvisage). 

## Frontend Tests
To run the Protractor end-to-end test, you need to install Protractor: 

```npm install -g protractor```

```webdriver-manager update```

You need to start the Zenvisage server (by running `run.sh` to setup Zenvisage on `http://localhost:8080/` by default) before running the test:

```cd src/main/webapp/test```

```protractor conf.js```

The frontend tests are located in `zenvisage/src/main/webapp/test/`. Currently, our protractor tests covers basic test logic, parameter scanning for various control options, and basic test for constructing dynamic classes.

## Backend Tests
To run the JUnit tests, you can execute the script, which runs the tests using `maven`:

```sh scripts/run-test.sh```

 You can also run JUnit test inside the Eclipse IDE using "Run as > JUnit Tests", as shown in this [tutorial](https://www.tutorialspoint.com/junit/junit_plug_with_eclipse.htm). The JUnit tests are located inside `zenvisage/src/test/java/edu/uiuc/zenvisage`. We currently cover 5 different test suites, including `classcreation` (testing for dynamic class creation), `data` (tests various database-related queries), `similaritysearch` (tests various data processing and statistical functionalities used in similarity search), `ZQL/ZQLComplete` (testing ZQL query and ZQL-constructed analysis workflow processes).  