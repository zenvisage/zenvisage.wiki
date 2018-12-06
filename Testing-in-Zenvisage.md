# Running Tests

Zenvisage runs a series of test suites to ensure the correctness of the functionalities. Zenvisage's test suite includes Protractor for end-to-end testing and JUnit test for the Java backend code. The status of the latest build in Travis CI can be seen [here](https://travis-ci.org/zenvisage/zenvisage). 

To run the Protractor end-to-end test, you need to install Protractor: 

```npm install -g protractor```

```webdriver-manager update```

You need to start the Zenvisage server (by running `run.sh` to setup Zenvisage on `http://localhost:8080/` by default) before running the test:

```cd src/main/webapp/test```

```protractor conf.js```

To run the JUnit tests, you can execute the script, which runs the tests using `maven`:

```sh scripts/run-test.sh```

# Backend Tests

1. GraphExecutionTests
 * TestBasicQueryExecution
 * TestBasicQueryAllZExecution
 * TestSketchQueryExecution
 * TestAdvancedSketchQueryExecution
 * TestExpertSketchQueryExeuction
 * TestScatterQueryExecution
 * TestAggregateScatterQueryExecution
 * TestAdvancedScatterQueryExecution
 * TestIncreasingQueryExecution
 * TestCrossProductProcessQueryExecution
 * TextNewCrossProductExecution
 * TestOnevsManyQueryExecution
 * TestPairwiseProcessQueryExecution
 * TestXYProcessQueryExecution
 * TestXYConstraintProcessQueryExecution
2. ZQLTableToGraphTest
 * TestBasicQuery
 * testQueryWithProcess
3. ClassCreationTest
 * TestInputParsing
4. ZQLParserTest
 * testAxis
 * testParseScript
5. NormalizationTest
 * testLinearNormalization
6. InterpolationTest
 * testInterpolation
7. ZQLtoSQLTest
 * testZQLParser
8. SmoothingTest
 * testMovingAverage
 * testExponential
 * testLeoss
 * testGaussian
 * testZeroCoefficient
9. DistanceTest
 * testEuclidean
 * testDTW
 * testSegmentation
 * testMVIP
 * testSameVector
 * testInequalLength
10. ChartOutputTest
 * testNormDist
11. SQLQueryExecutorTest
 * connectionTest
 * simpleTableTest
 * tablelistTest

# Frontend Tests

1. Basic Checks
 * Title Equality Test
 * Check that score@rank n > score@rank m, where n<m
 * Switch to different datasets and ensuring basic checks satisfied
2. Control Settings
 * Switch to different similarity metrics
 * Switch to different aggregation functions
 * Switch to different options
3. Data Smoothing
 * Vary all Option + Sliders
4. Dynamic Class 
 * Testing Basic Two DCC creation