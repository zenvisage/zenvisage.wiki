Zenvisage runs a series of test suites to ensure the correctness of the functionalities. Zenvisage's test suite includes Protractor for end-to-end testing and JUnit test for the Java backend code. The status of the latest build in Travis CI can be seen [here](https://travis-ci.org/zenvisage/zenvisage). 

To run the Protractor end-to-end test, you need to install Protractor: 

```npm install -g protractor```

```webdriver-manager update```

You need to start the Zenvisage server (by running `run.sh` to setup Zenvisage on `http://localhost:8080/` by default) before running the test:

```cd src/main/webapp/test```

```protractor conf.js```

To run the JUnit tests, you can execute the script, which runs the tests using `maven`:

```sh scripts/run-test.sh```
