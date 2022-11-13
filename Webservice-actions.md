# Webservice Actions 

## HTTP Methods

### 1.	postRestRequest


**Description**: This function is used to perform POST action on a Rest API.

**Input Format** : @Expected Payload



**Example:**

| ObjectName | Input                  | Condition |
|------------|------------------------|-----------|
| Webservice | @Payload (from Editor) |           |
| Webservice | Sheet:Column           |           |
| Webservice | %dynamicVar%           |           |


Inputs in the Input column can be either hardcoded , passed inside the JSON editor which is capable of parameterising the Payload (Press ctrl+space to see the list of variables available ), passed from the data sheet (datasheet name : column name) or passed from a variable value (%variable name%), as given in the above example. 



### 2.	putRestRequest


**Description**: This function is used to perform PUT action on a Rest API.

**Input Format** : @Expected Payload



**Example:**

| ObjectName | Input                    | Condition |
|------------|--------------------------|-----------|
| Webservice | @Payload (from Editor)   |           |
| Webservice | Sheet:Column             |           |
| Webservice | %dynamicVar%             |           |


Inputs in the Input column can be either hardcoded , passed inside the JSON editor which is capable of parameterising the Payload (Press ctrl+space to see the list of variables available ), passed from the data sheet (datasheet name : column name) or passed from a variable value (%variable name%), as given in the above example.



### 3.	postSoapRequest

**Description**: This function is used to perform POST action on a SOAP API.

**Input Format** : @Expected Payload



**Example:**

| ObjectName | Input                  | Condition |
|------------|------------------------|-----------|
| Webservice | @Payload (from Editor) |           |
| Webservice | Sheet:Column           |			  | 
| Webservice | %dynamicVar%           |           |

Inputs in the Input column can be either hardcoded , passed inside the XML editor which is capable of parameterising the Payload (Press ctrl+space to see the list of variables available ), passed from the data sheet (datasheet name : column name) or passed from a variable value (%variable name%), as given in the above example. 



### 4.	getRestRequest

**Description**: This function is used to perform GET action on a Rest API.




**Example:**

| ObjectName | Input        | Condition |
|------------|--------------|-----------|
| Webservice |              |           |



### 5.	deleteRestRequest


**Description**:  This function is used to perform DELETE action on a Rest API.



**Example:**

| ObjectName | Input        | Condition |
|------------|--------------|-----------|
| Webservice |              |           |



## Assertions

### 6.	assertResponseCode


**Description**: This function is used to validate the response code of SOAP/REST response.

**Input Format** : @Expected code

**Example:**

| ObjectName | Input        | Condition |
|------------|--------------|-----------|
| Webservice | @Code        |           |
| Webservice | Sheet:Column |           |
| Webservice | %dynamicVar% |           |

Inputs in the Input column can be either hardcoded , passed from the data sheet (datasheet name : column name) or passed from a variable value (%variable name%), as given in the above example.


### 7.	assertResponseMessage


**Description**: This function is used to validate the response message of SOAP/REST response.


**Input Format** : @Expected message

**Example:**

| ObjectName | Input        | Condition |
|------------|--------------|-----------|
| Webservice | @Message     |           |
| Webservice | Sheet:Column |           |
| Webservice | %dynamicVar% |           |


Inputs in the Input column can be either hardcoded , passed from the data sheet (datasheet name : column name) or passed from a variable value (%variable name%), as given in the above example.



### 8.	assertResponsebodycontains


**Description**: This function is used to validate whether the response body of SOAP/REST request contains an expected text or not.

**Input Format** : @Expected Text



**Example:**


| ObjectName | Input        | Condition |
|------------|--------------|-----------|
| Webservice | @Text        |           |
| Webservice | Sheet:Column |           |
| Webservice | %dynamicVar% |           |

Inputs in the Input column can be either hardcoded , passed from the data sheet (datasheet name : column name) or passed from a variable value (%variable name%), as given in the above example.




### 9.	assertJSONelementEquals


**Description**:  This function is used to validate whether a certain JSON tag of the response body of REST request contains an expected text or not.

**Input Format** : @Expected Text

**Condition Format** : JSON Path of the tag

**Example:**


| ObjectName | Input        | Condition |
|------------|--------------|-----------|
| Webservice | @Text        | JSON Path |
| Webservice | Sheet:Column | JSON Path |
| Webservice | %dynamicVar% | JSON Path |

Inputs in the Input column can be either hardcoded , passed from the data sheet (datasheet name : column name) or passed from a variable value (%variable name%), as given in the above example.

The Condition expects a JSON Path in the format : $.JSONPath. Please follow the example in Appendix I.




### 10.	assertXMLelementEquals


**Description**: This function is used to validate whether a certain XML tag of the response body of SOAP request contains an expected text or not.

**Input Format** : @Expected Text

**Condition Format**: XPath of the tag


**Example:**


| ObjectName | Input        | Condition |
|------------|--------------|-----------|
| Webservice | @Text        | XPath     |
| Webservice | Sheet:Column | XPath     |
| Webservice | %dynamicVar% | XPath     |

Inputs in the Input column can be either hardcoded , passed from the data sheet (datasheet name : column name) or passed from a variable value (%variable name%), as given in the above example.

The Condition expects a XPath in the format : /Parent/Child/text(). Please follow the example in Appendix II.





## Store Data



### 11.	storeJSONelementInDataSheet


**Description**: This function is used to store a certain JSON tag value inside the response body of REST request, into a respective column of a given datasheet.

**Input Format** : @Expected datasheet name:column name

**Condition Format**: JSONPath of the tag



**Example:**

| ObjectName | Input        | Condition |
|------------|--------------|-----------|
| Webservice | Sheet:Column | JSON Path |

Note: Ensure that your data sheet doesn't contain column names with spaces. 

The Condition expects a JSON Path in the format : $.JSONPath. Please follow the example in Appendix I.





### 12.	storeXMLelementInDataSheet


**Description**: This function is used to store a certain XML tag value inside the response body of SOAP request, into a respective column of a given datasheet.

**Input Format** : @Expected datasheet name:column name

**Condition Format**: XPath of the tag



**Example:**



| ObjectName | Input        | Condition |
|------------|--------------|-----------|
| Webservice | Sheet:Column | XPath     |


Note: Ensure that your data sheet doesn't contain column names with spaces. 

The Condition expects an XPath in the format : /Parent/Child/text(). Please follow the example in Appendix II.




### 13.	storeJSONelement


**Description**: This function is used to store a certain JSON tag value inside the response body of REST request, into a variable.

**Input Format** : @JSONPath of the tag

**Condition Format**: %variable name%


**Example:**

| ObjectName | Input        | Condition |
|------------|--------------|-----------|
| Webservice | @Json Path   | %var%     |
| Webservice | Sheet:Column | %var%     |
| Webservice | %dynamicVar% | %var%     |

The Input expects a JSON Path in the format : $.JSONPath. Please follow the example in Appendix I.

The Condition expects the name of a variable in this format : %var% where ‘var’ is the variable name.




### 14.	storeXMLelement


**Description**: This function is used to store a certain XML tag value inside the response body of SOAP request, into a variable.

**Input Format** : @XPath of the tag

**Condition Format**: %variable name%



**Example:**



| ObjectName | Input        | Condition |
|------------|--------------|-----------|
| Webservice | @XPath       | %var%     |
| Webservice | Sheet:Column | %var%     |
| Webservice | %dynamicVar% | %var%     |


The Input expects an XPath in the format : /Parent/Child/text(). Please follow the example in Appendix II.

The Condition expects the name of a variable in this format : %var% where ‘var’ is the variable name.


### 15.	storeResponseBodyInDataSheet


**Description**: This function is used to store the response body of SOAP/REST request, into a respective column of a given datasheet.

**Input Format** : @Expected datasheet name:column name




**Example:**

| ObjectName | Input        | Condition |
|------------|--------------|-----------|
| Webservice | Sheet:Column |           |

Note: Ensure that your data sheet doesn't contain column names with spaces. 



### 16.	storeHeaderElementByName


**Description**: This function is used to store a Header Value of the response of SOAP/REST request, into a variable.

**Input Format** : @Header Name

**Condition Format** : %variable name%



**Example:**



| ObjectName | Input        | Condition |
|------------|--------------|-----------|
| Webservice | @Header Name | %var%     |
| Webservice | Sheet:Column | %var%     |
| Webservice | %dynamicVar% | %var%     |


## Common Methods


### 17.	setEndPoint


**Description**: This function is used to set the End Point for a Rest/SOAP API. 


**Input Format** : @End point



**Example:**



| ObjectName  | Input                    | Condition |
|-------------|--------------------------|-----------|
| Webservice  | @EndPoint (from Editor)  |           |
| Webservice  | Sheet:Column             |           |
| Webservice  | %dynamicVar%             |           |

Inputs in the Input column can be either hardcoded , passed inside the Endpoint editor which is capable of parameterising the Endpoint (Press ctrl+space to see the list of variables available ), passed from the data sheet (datasheet name : column name) or passed from a variable value (%variable name%), as given in the above example. 



### 18.	addHeader


**Description**:  This function is used to add a header for a Rest/SOAP API request.

**Input Format** : @HeaderName=HeaderValue


**Example:**



| ObjectName | Input                           | Condition |
|------------|---------------------------------|-----------|
| Webservice | @HeaderName=HeaderValue         |           |
| Webservice | Sheet:Column                    |           |
| Webservice | %dynamicVar%                    |           |

Inputs in the Input column can be either hardcoded , passed from the data sheet (datasheet name : column name) or passed from a variable value (%variable name%), as given in the above example. 




### 19.	closeConnection


**Description**: This function is used to close a connection for a Rest/SOAP API request.


**Example:**


| ObjectName | Input        | Condition |
|------------|--------------|-----------|
| Webservice |              |           |


Inputs in the Input column can be either hardcoded , passed from the data sheet (datasheet name : column name) or passed from a variable value (%variable name%), as given in the above example.



### 20.	setBasicAuthorization


**Description**: This function is used to set Basic Authorization for a Rest/SOAP API request.

**Input Format** : @EncryptedAuthorizationDetails



**Example:**



| ObjectName | Input                           | Condition |
|------------|---------------------------------|-----------|
| Webservice | @ EncryptedAuthorizationDetails |           |
| Webservice | Sheet:Column                    |           |
| Webservic  | %dynamicVar%                    |           |


Inputs in the Input column can be either hardcoded , passed from the data sheet (datasheet name : column name) or passed from a variable value (%variable name%), as given in the above example.


### Appendix I

#### JSON Path Example :

JSON Body :

```JSON
{ 
   "name":"TestName",
   "salary":"12300",
   "age":"29"
}
```

JSON Path for retrieving “TestName” is `$.name` 


### Appendix II

#### XPath Example :

XML Body :

```xml
<root xmlns:foo="http://www.foo.org/" xmlns:bar="http://www.bar.org">
	<actors>
		<actor id="1">Christian Bale</actor>
		<actor id="2">Liam Neeson</actor>
		<actor id="3">Michael Caine</actor>
	</actors>
</root>
```

XPath for retrieving “Liam Neeson” is `/root/actors/actor[2]/text()` or simply `//actor[2]/text()` 



### Appendix III

#### How a complete Request Test Case should look like -

1.	A request should contain a `setEndPoint` action. This action is always marked in blue.
 
2.	A request should contain an HTTP Method . This action is always marked in green.
 
3.	A request should contain a `closeConnection` action. This action is always marked in brown.

 

### Appendix IV

#### Troubleshooting :
1.	If you get an error like this :

`PKIX path building failed: sun.security.provider.certpath.SunCertPathBuilderException: unable to find valid certification path to requested target` - You need to add the certificate of the application whose APIs you are trying to test.

To add the certificate follow the steps below :

a.	Download the certificate
b.	Import the Trusted Root Certificate into your cacerts keystore, using following command :
`keytool -import -trustcacerts -keystore $JAVA_HOME/jre/lib/security/cacerts -storepass changeit -alias Root -import -file mycertificate.pem`
