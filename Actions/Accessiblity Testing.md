# Actions 

## Accessibility

### testAccessibility


**Description**: This function will generate the accessibility report for the entire web
page based on the input parameters passed, Report name is mandatory under the
input.

**Example:**

| ObjectName | Input                                         | Condition |
|------------|-----------------------------------------------|-----------|
| browser    | @ReportName                                   |           |
| browser    | @ReportName @include tagName                  |           |
| browser    | @ReportName @exclude tagName                  |           |
| browser    | @ReportName @include tagName @exclude tagName |           |
| browser    | @ReportName @Options{}                        |           |

Inputs in the Input column can be either **hardcoded** (in this case the data is preceded by a "**@**"), passed from the data sheet (**datasheet name : column name**) or passed from a variable value (**%variable name%**), as given in the above example.


### testAccessibilityElement


**Description**: This function will generate the accessibility report for a particular web
element based on the input parameters passed. The input parameters are optional.
In case no input parameter is passed the report will be generated for all tags associated with the element, the default name for the report will be the name of the
element.

**Example:**

| ObjectName | Input                   | Condition |
|------------|-------------------------|-----------|
| WebObject  | @ReportName             |           |
| WebObject  | @ReportName @Options{}  |           |



