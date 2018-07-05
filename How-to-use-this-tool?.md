# Welcome to the SeleniumTest wiki!
##### Table of Contents  
[First step](#first-step)  
[WorkSpace structure](#WorkSpace-structure)  
[Test data](#test-data)  
[Test report](#test-report)  
[Test script](#test-script)  
[Test suite](#test-suite)  
[Start your automation testing](#start-your-automation-testing)
## First step
For using this tool, you will follow these steps to initial your test workspace:

- Clone or download this repository into your local machine

- Using your favorite IDE or Maven tool to build project.
Maven command: `mvn package`

- Go to target folder to get the runnable Jar file and put it into your test workspace (refer to the [WorkSpace structure](#WorkSpace-structure) below).

## WorkSpace structure  
![Project Structure](https://github.com/tuyen/SeleniumTest/blob/master/Documentation/project%20structure.png)

The test workspace structure is as the above image.

1. **Driver** folder: this folder will contain all WebDriver for Chrome or Firefox (Windows or Linux version).

2. **TestData** folder: this folder will contain all test data using for testing. Test data file is in excel format. Each test data is in key-value pair. For detail refer to the [Test data](#test-data) session.

3. **TestReport** folder: this folder will contain all generated test report each time you run the tool. A folder named as current run date-time will contain the report for this run.

4. **TestScript** folder: this folder will contain all test scripts in excel format. The test script file will be describe in detail in [Test script](#test-script) session.

5. **TestSuite** folder: this folder will contain a TestSuite.xlsx file. This file will determine which test script to run. [TestSuite file in detail](#test-suite)

6. **SeleniumTest.properties** file: this is the default configuration for the tool to run.

7. **SeleniumTest.jar** file: this is the tool after your build the project.

## Test data
Test data file format:

| Key           | Value         | Description  |
| ------------- |:-------------:| ------------:|
| username      | tuyen         | user name    |
| password      | tuyen         | password     |

- Test data will be added row by row in excel file. Each test data is a key-value pair.

- Key column: key of this data row, this key will be used in test script file like this one: `#username`. **Key must be unique**

- Value column: value of corresponding key

- Description column (optional): this column using for describing the data

## Test script
Test script file format:

|Run| Action           | Object           | Parameters          | Comment                                           |
|---| ---------------- |:----------------:|:-------------------:| :------------------------------------------------:|
|r  | ImportData       |                  | TestData.xlsx       | Import TestData.xlsx into system for future use   |
|r  | OpenBrowser      | GC               | https://google.com  | Open Chrome browser and navigate to google.com    |
|   | SetText          | //*[@id="lst-ib"]| #username           | Enter the value of #username from test data into search box  |

- Test script file contain multiple test step, each test step per row.

- **Run** column: this column determine a test step will be run or not. **r** is run and **blank** is not

- **Action** column: this column will specify which action the tool will do. The action keyword must get from [keyword file](https://github.com/tuyen/SeleniumTest/blob/master/Documentation/Keyword.xlsx)

- **Object** column: this column is corresponding with the action (refer to the keyword file for detail)

- **Parameters** column: this column is parameter for the action keyword (refer to the keyword file for detail).

- **Comment** column (optional): this column is optional column for describe the test step.

## Test suite
Test suite file format:

| Run | Test Script      |
| --- |:----------------:|
|     | TestScript1.xlsx |
| r   | TestScript2.xlsx |

- Test suite file will determine which test script to run. Each test script in one excel row.

- **Run** column: specify run this test script or not. **r** will run, **blank** will not.

- **Test Script** column: specify test script name.

## Start your automation testing
You have learnt about the test workspace also the detail of each file your workspace. In this part you will step by step using this tool to test any website as your need.

1. Write test script, test data. To start testing a website, you will need to create a test script file, describe each test step you need to do also prepare the corresponding test data.

2. Register your test script file in the TestSuite.xlsx

3. Run the tool by command: `java -jar SeleniumTest.jar`

4. Get a cup of coffee and wait for the tool automate all step finish.

5. Tool run finished and test report has been generated. To to **TestReport** folder to check your report

6. You're done, post bug (if any) and report to your team.