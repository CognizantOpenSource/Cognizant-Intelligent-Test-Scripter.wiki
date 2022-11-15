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

## Where to use the Global Data?

Identify the Data column name which is common across multiple data sheets.

![](Images/GlobalDataSheet1.png)

Select that data value and click on **global data** icon, as shown in the image above.Give the global data id, in the respective window, as shown below,

![](Images/GlobalDataSheet2.png)

You will get the global id in the global data sheet, as shown below.

![](Images/GlobalDataSheet3.png)

<br>

## **<u>Impact Analysis</u>**

## Impact Analysis At Object, Flow And TestData Level

 Cognizant Intelligent Test Scripter has a feature to get the list of impacted testcases, if there is any change in the object properties, reusable component or in testdata sheet. User can quickly validate the change by running the test cases which are impacted.

## How To Perform Impact Analysis?

**Object Level** 

 * In the Object Repository, right-click the modified object and select the option **Get Impacted TestCases**.

![](Images/ImpactAnalysis1.png)

 * In the Impacted TestCases dialog box, the list of impacted test cases will beshown. Select the required test cases and click **Create as TestSet** Now a new testset will be created.

 ![](Images/ImpactAnalysis2.png)

 In the Execution panel, you can see the newly created test set under the releasename. The test set will contain the selected test cases and reusables that havebeen affected due to the modifications done to that object.You can rename the testset accordingly.

 ![](Images/ImpactAnalysis3.png)

 *  Now, select the test cases that you wish to run and click the **run **button.

**Flow Level**

 * In the Reusable Components section, right-click the modified reusable and selectthe option ‘**Get Impacted TestCases**’.

 ![](Images/ImpactAnalysis4.png)

 You can create a new Test Set containing the required Test cases and run thesame from the Execution Panel.


**Test Data Level**

• In the Test Data section, right-click the modified data sheet and select the option ‘**Get Impacted TestCases**’.

![](Images/ImpactAnalysis5.png)

• You can create a new Test Set containing the required Test cases and run thesame from the Execution Panel.

<br>

## **<u>Object Property Hierarchy</u>**

## Setting the Object Property Hierarchy at Project, Page and Object Level

 You can change the priority of properties of a web element based on which elements are identified at Object, Page and Project level in the Object Repository.

## Why is it needed?

 * Any object property, by which we can identify the object uniquely can be set at high priority to reduce the time taken to identify the object on the Web application.

 * Instead of setting the property hierarchy for each object individually, the hierarchy can be set at the project or the page level. As a result all the objects within the same page or project will follow the same property hierarchy, enabling easy identification of objects.

## When will it be useful?

If the objects **id/name** is dynamic in nature, we can set the object priority to relative **xpath/CSS** to identify the object.

## How can we implement it?

 *  To change priority at **Object level** , select an Object in Object Repository then in the object properties table shuffle the attributes using **Up arrow or Down arrow**. Now the object will be identified using the changed the property attribute.

 * To change priority at **Page level**, set the property hierarchy in the Properties pane.Then, right click, go to
**Set Priority** and select the option **Set Priority to Page** . Now all the objects within the page will follow the same hierarchy.


![](Images/ObjectPropertyHierarchy1.png)

![](Images/ObjectPropertyHierarchy2.png)

![](Images/ObjectPropertyHierarchy3.png)

 * To change priority at **Project level** , set the property hierarchy in the Properties pane. Then, right click, go to **Set Priority** and select the option **Set Priority to All** .Now all the objects within the project will follow the same hierarchy.

![](Images/ObjectPropertyHierarchy4.png)

![](Images/ObjectPropertyHierarchy5.png)

![](Images/ObjectPropertyHierarchy6.png)

 * To change priority for **selected objects** , select the objects and set the property hierarchy in the Properties pane. Then, right click, go to **Set Priority** and select the option **Set Priority to Selected** . Now the selected objects will follow the same hierarchy.

 ![](Images/ObjectPropertyHierarchy7.png)

![](Images/ObjectPropertyHierarchy8.png)

![](Images/ObjectPropertyHierarchy9.png)

![](Images/ObjectPropertyHierarchy10.png)

<br>

## **<u>Rename and Re factor</u>**

## Rename and Refactor the components

 Cognizant Intelligent Test Scripter comes with an option to rename and refactor the object, test case, data sheet and reusable component names

Consider the example, given below,

 * I want to refactor the object “**billName**”.

 ![](Images/RenameandRefactor1.png)

 * Go to the Object Repository section, select the object and perform a right –click. Choose “**Rename Object**” or press **F2**

![](Images/RenameandRefactor2.png)

 * The object gets refactored automatically in all the locations, wherever it is used

![](Images/RenameandRefactor3.png)

 * The same procedure can be applied to test cases, test data sheets and reusablecomponents as well.

<br>

## **<u>Report Sharing</u>**

## Rename and Refactor the components

 ## Not Able To View Reports Properly When Shared?

When you run any script from design or execution panel, the reports will be availablein the location,**<installation location>\Projects\\Results**.

If you just share the **.html** files, your report will open as shown below,

![](Images/ReportSharing1.png)

This is because of the absence of the media folder found in the **<installationlocation>\Projects\<your project>\Results location**. The media folder contains allthe necessary **js, css** and other files required to present the report file.

So ensure that you share the entire results folder found in the location **<installationlocation>\Projects\<your project>\Results**. You can compress and share the zipped file.

You can also create standalone reports for the test cases or test sets. Before execution, go to **Configurations->Options** and enable the **Create Standalone Report** checkbox. After execution, the reports created will be standalone and can be sharedindependently without the Results folder.

<br>

## **<u>Test Data Navigation</u>**

## Using The Test Data In The Test Case

 * To use the Test Data in the Test Case, double click the **Input** Column. A list ofavailable data sheets will be displayed.


![](Images/TestDataNavigation1.png)

 * Select the required Data Sheet. A list of columns present in the data sheet willbe displayed, after giving a colon.


![](Images/TestDataNavigation2.png)

 * Select the required column.

> **Note:** You can also use the test data sheet in the test case by clicking anddragging the respective column of the data sheet and dropping it under the inputsection. This will automatically populate the datasheet and column name for thedata required for that test step.

## Delete A Test Data Sheet

 * To delete a test data sheet, right click the sheet name and click **Delete**.


![](Images/TestDataNavigation3.png)

<br>

## **<u>Use Existing Browser</u>**

## Use Existing Browser

**Use Case:**

If you want to run all the test cases in your test set in one session in the same browser in which the first test case is configured, then you can use this option.

**How To Use:**

 * Create a test set in the execution panel

 * Choose the browser name for the first test case alone, which is Chrome in the image below, the default browser for the other test cases will be Firefox

![](Images/UseExistingBrowser1.png)

 * With the test set selected on the left (Test Suite section), navigate to
**Configuration>Run Settings**

![](Images/UseExistingBrowser2.png)

 * In the Run settings window, check the option Use Existing Browser and click on Save

 * Now when you run the test set, all your test cases will be executed in thebrowser configured for the first test case in the test set in one session,irrespective of the browser names configured for the rest of the test cases.

> **NOTE:** This option is not applicable for parallel execution

<br>

## **<u>User Defined Variables</u>**

## User Defined Variables

In Cognizant Intelligent Test Scripter you can create a user defined variable and usethe variable to access data in multiple test cases.

## When Will It Be Useful?

This feature really comes in handy when you have to use the same data across multiple test cases.

If you are using global data sheet to pass data which is common to various testcases, you will have to map the data in the global data sheet to test data sheets ofthe respective test cases, which is a bit cumbersome.

If you are using the user defined variable, you can directly pass the variable value tothe test case i.e. mapping the data to the test data sheets in respective test casescan be skipped.

## How To Pass The Data To Your Test Case Using The User Defined Variable?

Suppose in all your test cases that you create, you 􀂦rst navigate to a particular URL and then perform your 􀂧ow, you can hard code the URL to all you test cases asshown below.

**Please note** there might be some cases where the URL is environment dependenti.e. the URL is different for different environment. In that case you will have to go to each and every test case in your project and change the URL in all the test cases manually.

![](Images/UserDefinedVariables1.png))

These issues can be eliminated by using user de􀂦ned variables to pass the commondata (URL in this case)

**To create a user defined variable?** 

Go to **Configurations -> Settings -> UserDefined**

![](Images/UserDefinedVariables2.png)

Add the variable and pass the value –

![](Images/UserDefinedVariables3.png)

Now, you will be able to use the variable inside your test case as shown below –

![](Images/UserDefinedVariables4.png)

If you wish to run the test case in different environment now, you can simply changethe value for the user de􀂦ned variable and the change will be re􀂧ected in all yourtest cases where the variable is used.

<br> 

## **<u>Wireframe Automation</u>**

Cognizant Intelligent Test Scripter supports **Early Automation** through development of test flows from **wireframes/mock UI** even before the application is built completely.

## How To Perform Wireframe Automation?
 * In the Object repository (**OR**), Create place holder pages to reflect your application pages by performing
**right-click** on the **project** and click **Add Page**

![](Images/WireframeAutomation1.png)

 * Right-click the Page created and click **Add Object**. Rename as per requirement.

![](Images/WireframeAutomation2.png)

 * Using the created objects, draft the test cases assigning respective actions to elements as per application flow

![](Images/WireframeAutomation3.png)

 * Once the application is available, use **Object Heal** to update the properties of the objects.

![](Images/WireframeAutomation4.png)

 * The test case created is ready for execution.
  
