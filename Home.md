# Welcome to the SeleniumTest wiki!
#### Table of contents
[What is SeleniumTest?](#what-is-seleniumtest)  
[Benefit of this tool?](#benefit-of-this-tool)  
[How does it work?](#how-does-it-work)  
[How to work with this tool?](#how-to-work-with-this-tool)  
[How does it work with CI?](#how-does-it-work-with-ci)  

## What is SeleniumTest?
SeleniumTest is an automation testing tool based-on Selenium WebDriver. This tool is intend to support for automation testers easy to use Selenium for testing without any line of code.

Based-on the core of Selenium WebDriver, this tool will translate a user test script from human language into Java language and run the test, test report also generated automatically.

This tool also support for integrating with CI system (Ex: Jenkins)

## Benefit of this tool?
- **None programming technical needed:** User of this tool don't need to have programming skill, just testing skill!

- **Easy to expand:** This tool is developed on Java, so that based-on your demand, you can customize this tool to support for your project's need. Ex: enhance features with API test, database test...

- **Automation test with less effort:** By using this tool, automation testers can reduce their work. Every thing need to do is just write your test script and run the tool.

- **Smart report:** The test report will generated automatically with full of test evidences.

## How does it work?


## How to work with this tool?
![Test Workflow](https://github.com/tuyen/SeleniumTest/blob/master/Documentation/test-workflow.png)

Easy to use with an easy workflow:

1. **Write test script:** first step, testers create test script files and prepare test data

2. **Run the tool:** next step, one click to run the tool

3. **Tool running:**

- Tool read the test scripts and test data

- Translate test script into programming language and run the test script step by step

- Generate test reports and evidences for each test script

4. **Check the report:** after the tool finish it's job. Tester will check test report

5. **If any bugs then report**

## How does it work with CI?
The tool can run via command line, so that as an administrator of CI system like Jenkins, you can easily configure Jenkins to run this tool. If the tool return 0 then all test successfully, otherwise if any test script fail the tool will return 1. Based-on the return result, configure Jenkins to do it's job.