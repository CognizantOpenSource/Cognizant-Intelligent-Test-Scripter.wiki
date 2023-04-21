## Custom Function & Source Code Maintenance

Cognizant Intelligent Test Scripter mostly covers all the functions under the predefined list of available actions. But some times your scenario might demand a new action to be implemented, for example performing PDF or Excel validation.This can be done by creating your own custom method.

## **Constraints For Custom Function**

Any custom function that is written to fulfill your requirements should follow the
below conditions.

 * Custom Functions should be **public**.

 * The return type of custom function should be **void**.

 * Do not provide any package declarations when you inject through Inject **Script**.

 * Custom Function should not contain parameters (use **Data** or **Input** or **Condition** variable for fetching data from the test case).

 * Custom method should contain the **Action** annotation in order for it to get auto suggested in the UI.

Ensure that you import all the jars mentioned below, in your java file containing the
custom method.

```
import com.cognizant.cognizantits.engine.commands.General;
import com.cognizant.cognizantits.engine.core.CommandControl;
import com.cognizant.cognizantits.engine.support.Status;
import com.cognizant.cognizantits.engine.support.methodInf.Action;
import com.cognizant.cognizantits.engine.support.methodInf.ObjectType;
import com.cognizant.cognizantits.engine.support.methodInf.InputType;
```

Your java class file containing the custom method should always have a constructor as shown below, since it must extend the **General** class.

```
public class SampleScript extends General {
public SampleScript(CommandControl cc) {
super(cc);
}

@Action(object = ObjectType.BROWSER, desc = "Description of Method", input = InputType.YES)
public void customfunction() {
try {
// CUSTOM CODE

} catch (Exception ex) {
Logger.getLogger(this.getClass().getName()).log(Level.OFF,null, ex);
  }
 }
}
```

To display the status of the custom action in the report, you can use the function **Report.updateTestLog** described below.

```
Report.updateTestLog("Userdefined Action ", "Operation Done successfully", Status.PASS);
```

To display with **custom html tags** in the report, use the following,

```
Report.updateTestLog("Userdefined Action ", "#CTAG &lt;b&gt; Operation Done successfully&lt;b&gt;;", Status.PASS);
```

## **Sample Custom Method**

For creating any Custom Method, a java class is required. The following sample code can be used for understanding the usage of various variables and functions that you can access in your custom method.

```
package com.cognizant.cognizantits.engine.commands;
import com.cognizant.cognizantits.engine.commands.General;
import com.cognizant.cognizantits.engine.core.CommandControl;
import com.cognizant.cognizantits.engine.support.Status;
import com.cognizant.cognizantits.engine.support.methodInf.Action;
import com.cognizant.cognizantits.engine.support.methodInf.ObjectType;
import com.cognizant.cognizantits.engine.support.methodInf.InputType;

//extend Command to access elements
//make sure you rename class name as well//Only For Inject script
//Make Sure U save or put ur java file in Userdefined folder//Only For Inject script

public class SampleScript extends General {
// create your own function

public SampleScript(CommandControl cc) {
super(cc);
}

public void textExe() {
Report.updateTestLog(Action, "textExe", Status.DONE);
executeTestCase("testWeb", "search");
}

@Action(object = ObjectType.BROWSER, desc = "open given url", input =
InputType.YES)
public void prinThis()
/**
* No argument should be specifed. Only then will your custom method
be executed.
*/
{
//To do any operations before and/or after execution of eachStep add your code to
//functions beforeStepExecution / afterStepExecution in
//Annotation.java inside com.cognizant.cognizantits.engine.core
package
//To do any operation after execution [execution is finished] add
your code to
//afterReportComplete function in
//SummaryReport.java inside
com.cognizant.cognizantits.engine.reporting package
// do ur action

try {
Element.click();//Object in ObjectName is resolved as
WebElement and assigned to this variable[Element]

System.out.println(ObjectName + "ObjectName used in ObjectColumn in the currentTestStep");

System.out.println(Description + "Description used in DescriptionColumn in the currentTestStep");

System.out.println(Action + "Action/Command used in ActionColumn in the currentTestStep");

System.out.println(Input + "Input used in InputColumn in the currentTestStep");

System.out.println(Data + "Resolved Input used in InputColumn in the currentTestStep");

System.out.println(Reference + "Reference/PageName used in ReferenceColumn in the currentTestStep");

System.out.println(getCurrentBrowserName() + "To get the current browserName");

//If you stored some dynamic value in a variable[%newVar%] you
can get the value from the variable using
String value = getVar("%newVar%");

System.out.println(value);

//If you want to access the userdefined data created from
options pane you can use it in two ways
//One
value = getVar("%userdefinedVar%");
value = getVar("userdefinedVar");//This also will work
//Two
value = getUserDefinedData("userdefinedVar");
System.out.println(value);

//If you want to store some value in a variable[%dyanmicVar%]
you can store the value into a variable using
//Scope is for Current Testcase

addVar("%dyanmicVar%", "Value to be Stored");

//Scope is for All

addGlobalVar("%dyanmicVar%", "Value to be Stored");

// Using Inbuilt findMethod

AObject.findElement(ObjectName, Reference); //To find thecurrent step's object

AObject.findElements(ObjectName, Reference); //To find the current step's object

// to access the object value pass ObjectNameand PageName as
inputs

// ObjectName=p
// PageName=Yahoo

WebElement element = AObject.findElement("p", "Yahoo");
List&lt;WebElement&gt; elementList = AObject.findElements("p",
"Yahoo");

// -----Using Conditioned FindMethod

element = AObject.findElement("p", "Yahoo",
ObjectProperty.Id);
elementList = AObject.findElements("p", "Yahoo",
ObjectProperty.ClassName);

//-----Using Own findMethod

element = Driver.findElement(By.id(Data));

// using this element u can perform selenium operations

element.sendKeys("Normal");
element.sendKeys(Data);

//To get a property of an object from ObjectRepository

String prop = AObject.getWebObject("pageName",
"objectName").getId();

prop = AObject.getWebObject(Reference,
ObjectName).getAttributeByName(ObjectProperty.Id); //to get current step object's id property

System.out.println(prop);

System.out.println("No of elements" + elementList.size());

// to access the data from DataSheets pass TestDataname and
// Column name as inputs
// Don't pass GlobalData as inputsheet
// SheetName,Columnname

String input = userData.getData("Sample", "Data1");

//To get values from specified Iteration and subiteration

input = userData.getData("Sample", "Data1", "1", "1");
userData.getNoOfSubIterations();

//To get values from specified Scenario, Testcase, Iteration and subiteration

input = userData.getData("Sample", "Data1", "scenario",
"testcase", "1", "1");
element.sendKeys(input);

//To write values into DataSheet Don't pass GlobalData as
inputsheet
// SheetName,Columnname,value

userData.putData("Sample", "Data1", "kk");

//to write values for specified Iteration and subiteration

userData.putData("Sample", "Data1", "kk", "1", "1");

//to write values for specified Scenario, Testcase, Iteration and subiteration

userData.putData("Sample", "Data1", "kk", "scenario","testcase", "1", "1");

TestDataModel tdModel = Control.getCurrentProject().getTestData().getTestDataByName("Your TestDatasheetName");

int rowsCount=tdModel.getRowCount();

for(int row=0;row&lt;tdModel.getRowCount();row++){

// Where orderId is a column in my data sheet

int colIndex= tdModel.getColumnIndex("orderId");

//To get value

String orderId=(String)tdModel.getValueAt(row,colIndex);

// To put values in to the sheet

tdModel.setValueAt("New Value", row, colIndex);
}

//To display in Report

Report.updateTestLog("Userdefined Action ", "Operation Done successfully", Status.PASS);

//To display in Report with custom html tags

Report.updateTestLog("Userdefined Action ", "#CTAG&lt;b&gt;Operation Done successfully&lt;/b&gt;", Status.PASS);

//To get the current Iteration

userData.getIteration();

//To get the current SubIteration

userData.getSubIteration();

//To get the current Scenario

userData.getScenario();

//To get the current Testcase

userData.getTestCase();

//To get the current BrowserName

System.out.println(getCurrentBrowserName());

// to stop the current iteration if u want to... based on condition

Boolean something = false;

if (something) {

SystemDefaults.stopCurrentIteration.set(true);
SystemDefaults.stopExecution.set(true); //Stop the execution

}
// To use inbuilt functions
//simple way
//make sure you set the Data,Element and other variables

new Basic(getCommander()).Click();

//Old school

executeMethod(element, "Click");

executeMethod("open", "@http://something");

executeMethod("open", input);

executeMethod(element, "Set", input);

//To execute Other Testcases//testWeb:search
// scearioname,testcasename,subiteration

executeTestCase("OnlineShopping", "BuyProduct", 2);

// scearioname,testcasename

executeTestCase("OnlineShopping", "BuyProduct");

// -----------------------//
} catch (Exception ex) {

Logger.getLogger(this.getClass().getName()).log(Level.OFF,
null, ex);

}
}

public void handleCondition()
/**
* No argument should be specifed. Only then will your custom method
be executed.
*/
throws UnCaughtException {

//Getting object from the object repository

WebElement element = AObject.findElement("ObjectName","PageName");

//Putting condition on object

if (element.isDisplayed()) {

//Calling another test case if the condition is matched
//Pass the Scenario name,Test case name and sub-iteration index

executeTestCase("testscenario1", "cancelTicket", 1);

Report.updateTestLog("Userdefined Action ", "inside reusable",Status.PASS);

//If needed you can break the test case also by calling existing functions

executeMethod("StopBrowser");
//
} else {

Report.updateTestLog("Userdefined Action ", "switch to origional", Status.DONE);
  }
 }
}
```

## How To Introduce Your Custom Method Through Inject Script?

If you have a simple custom code to introduce in to Cognizant Intelligent Test Scripter, you can go with **Inject script** option.

**Procedure for injecting custom script**

 * Navigate to **Automation->Inject Script** from the menu in the Cognizant Intelligent Test Scripter UI. A new dialog box will pop up as shown below

![](Images/CustomMethods1.png)

 * The various options available in this window are described below,

   * **Load Files**: Add your custom function **.java** files using the **Load button** or drag and drop your java files containing the custom methods

   * **Inject Script**: Select the files and click on inject script to inject the custom methods in those selected files 

   * **Open Help**: To open the help document

   * **Get Sample**: Will copy a sample code for inject script to the clip board, as shown in the prompt below,

![](Images/CustomMethods2.png)

Inject script requires **jdk** to compile your **.java **files in to **.class** files and run the
same.

If jdk path is not set in **Run.bat** or in **system path variable** or in **java home** then, the
following prompt will appear, to set the **jdk** path

![](Images/CustomMethods3.png)

In case of any compilation errors you can watch the console section of the Inject
script window.

> **Note:** After injecting your method, click on the icon and your custom method will be available in the UI, if you have given the Action method for validation in your custom method.

## How To Add External Libraries In Cognizant Intelligent Test Scripter?

Create your custom method that uses external jar(s) apart from the existing set
of libraries under the lib folder.

Always ensure that your custom method is working fine from your source code
before introducing it in to the tool

Place the jar files of your external libraries in the ./lib/clib folder

Export your custom method as a jar file.

Variables You Can Use In Your Custom Method

> Cognizant Intelligent Test Scripter provides some variables that are defined internally and can be used in your custom method for deriving various kinds of information like the action in execution or the value stored under the Input column and etc. Given below is the description about each of the variable or keyword on the basis of it's functionality and usage.

Cognizant Intelligent Test Scripter provides some variables that are defined variables in Cognizant Intelligent Test
Scripter.

 * **Driver**

     Type:WebDriver

This variable will store the instance of the Webdriver class for the current browser in
execution. Hence you can perform all the Driver related functions using this. For
example.

```
Driver.findElement(By.className(className))
WebElement element = Driver.findElement(By.id(Data))
```

 * **Element**

     Type:WebElement

This variable corresponds to the Object used under the ObjectName column of your currently executing test step. If there is no Object used in the ObjectName column of your Test step, then this variable will be Null. You can perform all WebElement related functions using this variable like for instance.

```
Element.click();//This will click on the respective Object which is used in the current test step.
```

 * **Data**

     Type:String

This variable stores the resolved data from the Input Column of the current test step
in execution. Suppose in your test case you have a test step like the one in the
screenshot.

![](Images/CustomMethods4.png)

Here the keyword Data will store the value present in the respective datasheet under
the respective column,as shown highlighted in the screenshot, which is the resolved
input.

```
System.out.println(Data + "Resolved Input used in InputColumn in the currentTestStep")//This will print the value pointed by '3' in the screenshot
```

 * **Input**

     Type:String

This variable stores the data present in the input column of the current test step.The
variable can be used as described below.

```
System.out.println(Input + "Input used in InputColumn in the currentTestStep");//This will print the value marked by the number '4'
in the screenshot.
```

 * **ObjectName**

     Type:String

This variable stores the name of the object given under the ObjectName column of
the current test step in execution.It refers to the value marked by the number 5 in
the screen shot.

```
System.out.println(ObjectName + "ObjectName used in ObjectColumn in the currentTestStep"); This will print the value marked by the number '5' in the screenshot.
```

 * **Description**

     Type:String

This variable stores the description present in the description column of the current
test step.It refers to the value marked by the number 6 in the screen shot.

```
System.out.println(Description + "Description used in DescriptionColumn in the currentTestStep"); This will print the value
marked by the number '6' in the screenshot.
```

 * **Action**

     Type:String

This variable stores the name of the action used in the Action column of the current test step. The Cognizant Intelligent Test Scripter Engine contains the definition for the action,used in the current test step, under the method whose name is nothing but the action name. It refers to the value marked by the number 7 in the screen shot.

```
System.out.println(Action + "Action/Command used in ActionColumn in the currentTestStep"); This will print the value marked by the number '7' in the screenshot.
```

 * **Reference**

     Type:String

This variable stores the Pagename given under the Reference column of the current test step in execution. The page name used here refers to the name of the page under which the corresponding object is stored in the object repository. It refers to the value marked by the number 8 in the screen shot.

```
System.out.println(Reference + "Reference/PageName used in ReferenceColumn in the currentTestStep"); This will print the value
marked by the number '8' in the screenshot.
```

## How To Execute A Specified Test Case From Your Custom Method?

There is an inbuilt method available with Cognizant Intelligent Test Scripter called **executeTestCase**, which can be used to execute a particular test case under a particular scenario.

```
public void executeTestCase(String scenarioName, String testCaseName);
public void executeTestCase(String scenarioName, String testCaseName,
int subIteration);
```

The above method will execute the test case under the particular scenario and for
that particular **subiteration**.

## How To Execute An Action From A Custom Method?

> A function called **executeMethod** is available with the Engine and is overloaded in 4 different ways as follows.The action name passed as an argument should be the same as the method for the corresponding action in the Engine.

```
public void executeMethod(WebElement element, String Action);
```

Using this function you can provide the element and the action name, in the
argument list, to execute the action on the element passed. For example,

```
executeMethod(element, "Click");
```

```
public void executeMethod(String Action, String Input);
```

Using this function you can execute the action on the current element which also
requires the information under the Input column or some String information that
can be given directly.For example,

```
executeMethod("Open", "@http://something");
executeMethod("Open", input);
```
```
 public void executeMethod(WebElement element, String Action, String Input);
```

Using this function you can execute the action on the element which requires the
information under the **Input column** or some String information that can be given
directly.For example,

```
executeMethod(element, "Set", input);
```

```
public void executeMethod(String Action);
```
This will just call the method of the action that was instructed. Any of these overloaded methods can be used that suits your requirements best.

Another method to call an action without using the **executeMethod** function is go with the code described below, Here, we have set the **Data variable** for the current step and called the set action for execution.

```
getCommander().Data = "guest";//This line will assign a value to the Data variable used in the current test step.
new Basic(getCommander()).Set();//This line will call the Set action under the Basic java class file.
```

Another example of using the **getCommander()** function to call an action is described below.Here the method containing the definition for the action **assertElementNotDisplayed** is available under the **AssertElement** java class file.

```
new AssertElement(getCommander()).assertElementNotDisplayed();//This line will just make a call to the action "assertlementNotDisplayed"
```
## How To Access An Object From The Object Repository?

It is possible to access a specific object from the object repository using the
function **AObject.findElement** as shown below.

```
WebElement element=AObject.findElement(ObjectName, Reference);
```

Now all element related functions can be used for this "element" variable like;

```
element.sendKeys(Data);
```

It is also possible to use conditioned find method.Suppose you want to find an
object on a web page using a particular property ,obtained from the stored set of
object properties, then you can use the following function.

```
WebElement element = AObject.findElement("p", "Yahoo",
ObjectProperty.Id);
```

In the example below, a list of objects so obtained can be accessed by storing them
in an **ArrayList**.

```
List &lt;WebElement&gt; elementList= AObject.findElements("p",
"Yahoo", ObjectProperty.ClassName);
```

In the above example object It is also possible to use conditioned find method.

Suppose you want to find an object on a web page using a particular property
,obtained from the stored set of object properties, then you can use the following
function.

```
WebElement element = AObject.findElement("p", "Yahoo",
ObjectProperty.Id);
```

In the example below, a list of objects so obtained can be accessed by storing them
in an **ArrayList**.

```
List &lt;WebElement&gt; elementList= AObject.findElements("p",
"Yahoo", ObjectProperty.ClassName);
```

In the above example object p under the **page** name **Yahoo** (from the object
repository) is found on the web page by using the Id property.


## How To Handle Conditions Inside A Custom Function?

It is possible to write a custom function, that checks for a condition and if the
condition passes it will execute a set of code and if it fails then it will execute a
different set of code.The custom method handleCondition defined below, will check
if the element is displayed and if so, it will execute the test case cancelTicket but if
it is not displayed then it will just update the report with a "DONE" status.

```
public void handleCondition() throws FrameworkException

// No argument should be given here. Only then will this function be
executed


//Getting object from the object repository

WebElement element = AObject.findElement("ObjectName", "PageName");

//Putting condition on object

if (element.isDisplayed()) {

//Calling another test case if the condition is matched
//Pass the Scenario name,Test case name and sub-iteration index

executeTestCase("testscenario1", "cancelTicket", 1);

Report.updateTestLog("Userdefined Action ", "inside reusable",Status.PASS);

//If needed you can break the test case also by calling existing functions

executeMethod("StopBrowser");

} else {

Report.updateTestLog("Userdefined Action ", "switch to origional",Status.DONE);

}
```

## How To Access A Test Data Sheet In Your Custom Method?

**Local Data sheet**

We have dedicated functions to access the data from the datasheet. The **getData**
function is overloaded in the following ways and can be used accordingly in your
custom method.

```
public String getData(String DataSheetName, String ColumnName);
```

Provide the name of the sheet (**Sample**) and column (**Data1**) that contains the data
and this function will return a string which is the value of the required data.For
instance,

```
String input = userData.getData("Sample", "Data1");
public String getData(String DataSheetName, String ColumnName, String
Iteration, String SubIteration);
```

Provide the name of the **sheet,column,iteration and sub iteration** values if you want
to be specificas shown in the example below;

```
String input = userData.getData("Sample", "Data1", "1", "1");
```
Here the data stored in the sheet **Sample** ,under the column **Data1** having the
**subiteration** and **iteration** value as 1 is stored in the input string variable.
Another way is to provide all the information as given above in the argument list and
also include the scenario and test case name.

```
public String getData(String DataSheetName, String ColumnName, String
ScenarioName,String TestCase, String Iteration, String SubIteration);
String input = userData.getData("Sample", "Data1", "scenario",
"testcase", "1", "1");
```

In the example above the data stored in the sheet **Sample** under the column **Data1**
and belonging to the testcase named **testcase** and **scenario** named scenario having
the iteration and subiteration value as **1** is stored in input string.

It is also possible to write in to the data sheet using the **"putData"** function:
The **putData()** function is overloaded in the following ways,

```
userData.putData("DatasheetName", "ColumnName", "value to be
written");
```

where **Sample** is the datasheet name ,**Data1** is the column name and **kk** is the value
to be written under the respective column.
You can also provide the **iteration** and **subiteration** values in the argument list,
userData.putData("DatasheetName", "ColumnName", "value to be written", "Iteration
value", "SubIteration value");
An example for this is,

```
userData.putData("Sample", "Data1", "kk", "1", "1");
```

where S**ample** is the datasheet name ,**Data1** is the column name and **kk** is the value
to be written under the respective column for the iteration and subiteration value of
**1**.
Apart from the information above you can also include the test case and scenario
name as shown below,

```
userData.putData("DatasheetName","columnName","value to be
written","scenario name","test case name","Iteration value",
"SubIteration value");
```

An example for the above scenario is shown below,

```
userData.putData("Sample", "Data1", "kk", "scenario", "testcase", "1",
"1");
```

where **Sample** is the datasheet name ,**Data1** is the column name,**testcase** is the
testcase name,**scenario** is the scenario name and **kk** is the value to be written under
the respective column for the iteration and subiteration value of **1**.

**Global Data Sheet**

To access a global data sheet from the custom method to read a global data value,
use the method below,

```
userData.getGlobalData(globalDataID, columnName);
EX: String datavalue=userData.getGlobalData("Glob1", "uname");
```

To write or update a global data sheet, call the method below in your custom
method,

```
userData.putGlobalData(globalDataID, columnName, value);
EX: userData.putGlobalData("Glob1", "uname", "guest");
```

> **Note:** As an alternative, you can use the following code to access the data sheet by its
name and update the same, traversing through every record in the test data sheet.

```
TestDataModel tdModel = Control.getCurrentProject().getTestData().getTestDataByName("Your TestDatasheetName");
tdModel.loadTableModel();
int rowsCount=tdModel.getRowCount();
for(int row=0;row&lt;tdModel.getRowCount();row++){

// Where orderId is a column in my data sheet

int colIndex= tdModel.getColumnIndex("orderId");

//To get value

String orderId=(String)tdModel.getValueAt(row,
colIndex);

// To put values in to the sheet

tdModel.setValueAt("New Value", row, colIndex);
}

```

## How To Stop The Current Execution/Iteration Based On A Condition?

The following code for instance can be used to stop the **current iteration** based on a
condition.

```
Boolean something = false;
if (something) {
SystemDefaults.stopCurrentIteration.set(true);
}
```

The following code can be used to stop the **current execution** based on a condition.

```
Boolean something = false;
if (something) {
SystemDefaults.stopExecution.set(true);//Stop the execution
}
```

## How To Get Information On The Iteration/Subiteration Value Of The Current Test Step?

It is possible to get the value of current iteration using the function **"getIteration",**

```
String var=userData.getIteration();
```

This function returns a string value containing the **Iteration number** of the current
iteration.
It is also possible to get the value of current subiteration using the function
**getSubIteration**,

```
String var=userData.getSubIteration();
```

This function returns a string value containing the **sub iteration number** of the
current sub iteration that is in execution.

## How To Get The Name Of The Scenario Or Test Case That Is Currently In Execution?

The **getScenario** function returns a string value containing the name of the current
scenario that is in execution.

```
String var=userData.getScenario();
```

The **getTestCase** function returns a string value containing the name of the current
test case in execution.

```
String var= userData.getTestCase();
```

## How To Get The Properties Of A Web Element?

It is possible to access the specific property of an element using the function
**AObject.getObjectProperty** described below.

```
String prop = AObject.getObjectProperty("pageName", "objectName",
ObjectProperty.Id);
```

In the above scenario pass the name of the **page** (under which the object is present
in the Object Repository),**object** and **object property** that you want to access.
You can also use the following the method to get the particular property of the
object from the OR.

```
String prop = AObject.getWebObject("pageName", "objectName").getId();
prop = AObject.getWebObject(Reference,
ObjectName).getAttributeByName(ObjectProperty.Id); //to get current
step object's id property
```


## How To Add Value To A Variable?

> Suppose you want to create a variable and define a value to it, you can go for
**addVar(arg1,arg2)** function or **addGlobalVar(arg1,arg2)** function.

The addVar(arg1,arg2) function takes the variable name and it's value as
parameters and is defined under the **com.cognizant.cognizantits.engine.commands.Command** java file as shown below,

```
public void addVar(String key, String val) {
Commander.addVar(key, val);
}
```

This function can be used as shown below:

```
addVar("%dyanmicVar%", "Value to be Stored");
```

The scope of this variable is only till the end of the execution of the test case in
which it is defined.

The **addGlobalVar(arg1,arg2)** function is used to add a value to a variable whose
scope is till the end of the execution of the testset ie) till the end of execution of the
last test case under the test set. This function can be used in your custom code as
shown below:

```
addGlobalVar("%dyanmicVar%", "Value to be Stored");
```

This function is defined as shown below under the **com.cognizant.cognizantits.engine.commands.Command** java file.

```
public void addGlobalVar(String key, String val) {
if (key.matches("%.*%")) {
key = key.substring(1, key.length() - 1);
}
Commander.putUserDefinedData(key, val);
}
```


## How To Access A Variable's Value In Your Custom Function?


The value of a variable created in your test case can be accessed using the function
**getVar** which is defined, as shown below, under the **com.cognizant.cognizantits.engine.commands.Command** java file.

```
public String getVar(String key) {
return Commander.getVar(key);
}
```
This function can be used,as shown below, in your custom method. Provide the
variable name between two percentage symbols.

```
String value = getVar("%newVar%");
System.out.println(value);
```
Suppose you have defined some variables in the **userdefined** tab of the Settings
window, which can be opened by navigating through **Configuration>Settings**, then
you can access them in your custom method in two ways:

One way is to use the **getVar** function as shown below.

```
String value;
value = getVar("%userdefinedVar%");
value = getVar("userdefinedVar");//This also will work
```

The other way is to use the getUserDefinedData function,which is similar to the
getVar ,but can only be used for accessing the user defined data.

```
String value = getUserDefinedData("userdefinedVar");
System.out.println(value);
```
