Salesforce is known for introducing many unique features and functionalities. They can be customized to meet the requirements of clients.
However, testing often involves authenticating the customization features and the configuration on the basic Salesforce org. It can prove to be a challenging task, especially when only one custom code needs testing instead of Salesforce as a whole. At the onset, make sure you meet the Salesforce code coverage deployment requirements.

## Understanding the Core Testing Objectives:

The main objectives of core testing are:

* Checking code functionality
* Verifying the pre-deployment changes
* Ensuring system compliance with client needs
* Early detection of errors and bugs
* Ensuring functional flows are working perfectly

Your quality analysis team can do the manual Salesforce code coverage testing by dealing with tasks such as unit testing, system testing, regression testing, and integration testing.

Automatic testing can be carried out using the [code quality tools](https://www.codescan.io/blog/top-8-benefits-of-salesforce-code-quality-tools/). Check out from a large number of tools available for the purpose.
It works just like any other web-based application. The testing team will have a clear idea of the changes carried out. Most testers and developers use Sandbox environments for this purpose. The tested code is sent to production from here.

**Test Coverage**
In most projects, testers often face a situation in which they have to pull off the test classes coverage to know the status of the code. Testing is a critical component of the Software Development Life Cycle (SDLC).

Before taking the code to production, Salesforce makes sure that your code has at least 75 percent code coverage. This is recommended by Salesforce code coverage best practices. It gives you the assurance that your code will not break while in production.

The code coverage of our classes can be tested in various ways.

You can do it using the Salesforce CLI. It offers a simple way of recovering the Apex Code coverage by running the appropriate command
Code coverage can also be tested using the developer console. Go to Setup and access Apex Test Execution. Click on the Option tab and uncheck the ‘Store Only Aggregated Code Coverage’ option. Another method is to click on ‘View test history’ and clear all test history details.

SonarQube is an excellent tool for measuring code quality and code coverage. SonarQube code coverage Salesforce is an open-source and standalone service that provides an overview of the overall health of the source code. It is designed to inspect and evaluate everything affecting the codebase. It helps developers access and tracks all types of code analysis data.

All the classes must be compiled first to remove the chances of any errors before moving to the extraction stage. Only after this step should you run all the tests. This will help you identify the classes that are failing. Create a separate list for identifying them all. Using the best code quality coverage tools is imperative to get accurate results.

The next step is to compile all classes. For this, go to Setup and Apex Classes and click on ‘Compile all classes.’
After the classes are compiled, the overall code coverage for the org can be viewed by navigating to Overall Code Coverage from Setup.
When this step is completed, go to the developer console and write the query for the fields needed.

The next step in the process is using the tooling API. This must be used when you want access to the metadata of the org. You can recover lesser portions of metadata by tooling the SOQL potential of API for various [metadata types](https://www.codescan.io/blog/what-are-the-different-salesforce-metadata-types/). When you salvage minor pieces of data, it can result in enhanced performance. That’s why Tooling API is the best choice for developing interactive applications.

Ensure you have ticked the ‘Use Tooling API’ checkbox on the Dev Console. Check for extensions after you have executed the query. It appears on the topside right-hand corner of the browser. When you select the option, it will provide the CSV file for download. After downloading the file, you can further analyze the high or low coverage using the applicable formula.

With these steps, you will be able to view the percentage code coverage and the class you must work upon before moving to the production environment.
When big projects are involved, there are many orgs to handle. Generally, the Release Manager handles the deployment. When it comes to reworking, it is advisable to assign the low coverage test classes to the same professional. The actual creator can be determined by the following steps:
Extracting the name of the creator from DEV against different classes

Carrying out a Vlookup over the higher Org Excel Data and Dev Org data to extract the creator’s name.

**A VLOOKUP function has the following components:**
* The value you want to look up
* The range of the value
* Columns within the range defined

You will find 0 (Zero) or FALSE for an exact match against the value you are looking for and 1 (One) or TRUE if the match is approximate.


### Process For Matching Code Coverage Numbers For Production (Recommended)
You now know why test coverage is critical and how the data can be gathered for the same. The recommended processes for matching code coverage numbers for production:
* Use the full sandbox akin to the staging sandbox environment used for production deployments. It mimics the metadata and data in production. It also helps minimize differences in code coverage numbers between the two environments.
* Use test data to decrease dependencies on data in sandbox environments and production organizations.

If the deployment fails to production, the best way is to write more overall test cases and increase the code coverage. The aim should be to achieve 100 percent coverage and then attempt the deployment again.
 
If the deployment fails yet again, try to run local tests from the production organization. First, identify those test cases that offer less than 75 percent coverage. Once you do that, write additional tests for those classes to improve the code coverage.

## General Tips for Code Coverage

Make sure you have a fresh set of code coverage. At times, the code coverage numbers are not current as they are not refreshed even when updates are carried out to the Apex code in the organization.

To get an accurate estimate of the code coverage, rerun the Apex tests if the organization was updated since the last test run.

It is common knowledge that the overall test coverage of the organization will not include the managed package tests. There could be an exception when the managed package tests create a trigger. After running all the tests through the relevant Org, the code coverage is computed and includes coverage of managed package code. It is recommended you run the deployment in a sandbox first. A validation deployment can also help verify code coverage. These are all part of Salesforce code coverage requirements.

It is understood that code coverage depends on the sum total number of lines of code. So if there’s any addition or deletion of code, it would influence the code percentage.
