* [Execution TimeOut](https://github.com/CognizantOpenSource/Cognizant-Intelligent-Test-Scripter/wiki/Tips_and_Tricks#Execution-Timeout)
* [Full Page Screenshots](https://github.com/CognizantOpenSource/Cognizant-Intelligent-Test-Scripter/wiki/Tips_and_Tricks#)
* [Global Data Sheet](https://github.com/CognizantOpenSource/Cognizant-Intelligent-Test-Scripter/wiki/Tips_and_Tricks#Full-Page-Screenshots)
* [Impact Analysis](https://github.com/CognizantOpenSource/Cognizant-Intelligent-Test-Scripter/wiki/Tips_and_Tricks#Impact-Analysis)
* [Object Property Hierarchy](https://github.com/CognizantOpenSource/Cognizant-Intelligent-Test-Scripter/wiki/Tips_and_Tricks#Object-Property-Hierarchy)
* [Rename and Refactor](https://github.com/CognizantOpenSource/Cognizant-Intelligent-Test-Scripter/wiki/Tips_and_Tricks#Rename-and-Refactor)
* [Report Sharing](https://github.com/CognizantOpenSource/Cognizant-Intelligent-Test-Scripter/wiki/Tips_and_Tricks#Report-Sharing)
* [Test Data Navigation](https://github.com/CognizantOpenSource/Cognizant-Intelligent-Test-Scripter/wiki/Tips_and_Tricks#Test-Data-Navigation)
* [Use Existing Browser](https://github.com/CognizantOpenSource/Cognizant-Intelligent-Test-Scripter/wiki/Tips_and_Tricks#Use-Existing-Browser)
* [User Defined Variables](https://github.com/CognizantOpenSource/Cognizant-Intelligent-Test-Scripter/wiki/Tips_and_Tricks#User-Defined-Variables)
* [Wireframe Automation](https://github.com/CognizantOpenSource/Cognizant-Intelligent-Test-Scripter/wiki/Tips_and_Tricks#Wireframe-Automation)

<br>

## **<u>Execution TimeOut</u>**

## Handling Execution Timeout Of Test Sets

Cognizant Intelligent Test Scripter provides an option to set the Execution timeoutof the test sets run from the execution panel. The default execution timeout is 300minutes (5 hours).

### When Is It Useful?

Suppose, you have a test set containing 10 test cases and it takes 7 hours toexecute all the test cases. As the default execution timeout is 5 hours, the test setwill run for the 5 hours and remaining test cases yet to run will be marked as ‘
**NoRun**’. Increasing the timeout will help.

### How Is It Done?

To set the execution timeout, go to **Configuration->Run settings**

Click the **Run settings** tab and set the execution timeout to the desired value.

> **Note:** The execution timeout must be given in minutes

 * Click **Save**.
 
> **Note**: To save the settings for the individual test sets, click on the test set andopen the Run settings to save or use the **Quick settings** option in the execution panel

![](Images/ExecutionTimeOut.png)

 * To check if the settings have been saved, go to **Projects->Project name->Settings->TestExecution->Release name->Testset name** and open the **RunSettings** file to view the settings.

 * If there are multiple test sets, the execution timeout must be set individually foreach set. 

<br>

## **<u>Full Page Screenshots</u>**

## Why The Browser Scrolls Up And Down At CertainSteps In The Application

While executing the test scripts, you might have observed that sometimes thebrowser scrolls up and down in a particular page in the application under test.

This might eventually increase the execution time of your scripts as well. Thebrowser scrolls up and down in order to take full page screen shots of the currentapplication page.

## How to stop the browser from scrolling while execution?

If it is not required to take full page screen shots, you can disable full pagescreenshots by following the steps –

 * Navigate to **Configurations -> Run Settings**

 * Uncheck the check box for “Take full page screen shots”, under **Run settings** tab.

![](Images/Full-Page-Screenshots.png)

 * You can also enable/disable the screenshots for the PASS or FAIL steps bychecking/unchecking the **Pass** or **Fail** checkboxes respectively

 <br>

## **<u>Global Data Sheet</u>**

## What is Global Data sheet?

Global Data sheet is used to contain data for example application URL, that can beused across multiple data sheets.

## How To Use Global Data Sheet?

For every project that is created in Cognizant Intelligent Test Scripter, a defaultglobal data sheet is generated.

### **Where to use the Global Data?**

Identify the Data column name which is common across multiple data sheets.

![](Images/GlobalDataSheet1.png)

Select that data value and click on **global data** icon, as shown in the image above.Give the global data id, in the respective window, as shown below,

![](Images/GlobalDataSheet2.png)

You will get the global id in the global data sheet, as shown below.

![](Images/GlobalDataSheet3.png)

