# Mobile

## Gesture

### swipeRight


**Description**: This function will swipe right (from left)

**Input Format** : @start,end (for example, @10,80 10-10 % of width, 80 -80 % of width)

**Input is Optional**

**Screenshot** : No


**Example:**

| ObjectName | Input        | Condition |
|------------|--------------|-----------|
| Browser    |              |           |
| Browser    | @value       |           |
| Browser    | Sheet:Column |           |
| Browser    | %dynamicVar% |           |



### swipeLeft


**Description**: This function will swipe left (from right)

**Input Format** :@start,end (for example, @80,10 10-10 % of width, 80 -80 % of width)

**Input is Optional**

**Example:**

| ObjectName | Input        | Condition |
|------------|--------------|-----------|
| Browser    |              |           |
| Browser    | @value       |           |
| Browser    | Sheet:Column |           |
| Browser    | %dynamicVar% |           |



### swipeDown

**Description**: This function will swipe down (from Top).

**Input Format** : @start,end (for example, @10,80 10-10 % of height, 80 -80 % of height)

**Input is Optional**

**Example:**

| ObjectName | Input        | Condition |
|------------|--------------|-----------|
| Browser    |              |           |
| Browser    | @value       |           |
| Browser    | Sheet:Column |           |
| Browser    | %dynamicVar% |           | 



### swipeUp

**Description**: This function will swipe up (from bottom)

**Input Format** :@start,end (for example, @80,10 10-10 % of height, 80 -80 % of height)

**Input is Optional**


**Example:**

| ObjectName | Input        | Condition |
|------------|--------------|-----------|
| Browser    |              |           |
| Browser    | @value       |           |
| Browser    | Sheet:Column |           |
| Browser    | %dynamicVar% |           | 



## Basic

### tap


**Description**:  Convenience method for tapping the center of an element on the screen

**Parameters** : fingers- number of fingers/appendages to tap with element - element to tap duration - how long between pressing down, and lifting fingers/appendages.

**Input Format** :@no.of.fingers ,time in seconds [1,1]


**Example:**

| ObjectName | Input        | Condition |
|------------|--------------|-----------|
| Mobile     |              |           |
| Mobile     | @value       |           |
| Mobile     | Sheet:Column |           |
| Mobile     | %dynamicVar% |           | 
 


### tapAt


**Description**: Convenience method for tapping a position on the screen

**Parameters** : fingers- number of fingers/appendages to tap with x - x coordinate y - y coordinate duration - how long between pressing down, and lifting fingers/appendages

**Input Format** :@no.of.fingers,x,y,time_in_seconds [1,50,60,1]


**Example:**

| ObjectName | Input        | Condition |
|------------|--------------|-----------|
| Browser    | @value       |           |
| Browser    | Sheet:Column |           |
| Browser    | %dynamicVar% |           | 



### zoom


**Description**: Convenience method for zooming in on an element on the screen. "zooming in" refers to the action of two appendages pressing the screen and sliding away from each other.

**NOTE**: This convenience method slides touches away from the element, if this would happen to place one of them off the screen, appium will return an outOfBounds error. In such a case, revert to using the MultiTouchAction api instead of this method.

**Example:**

| ObjectName | Input        | Condition |
|------------|--------------|-----------|
| Mobile     |              |           |



### pinch


**Description**: Convenience method for pinching an element on the screen. "pinching" refers to the action of two appendages pressing the screen and sliding towards each other.

**NOTE**: This convenience method places the initial touches around the element, if this would happen to place one of them off the screen, appium will return an outOfBounds error. In such a case, revert to using the MultiTouchAction api instead of this method.


**Example:**

| ObjectName | Input        | Condition |
|------------|--------------|-----------|
| Mobile     |              |           |



### toggleLocationServices


**Description**:  This function will toggle location Services from your settings.


**Example:**

| ObjectName | Input        | Condition |
|------------|--------------|-----------|
| Browser    |              |           |



### zoomAt


**Description**: This function will zoom at the user-provided location.

**Input Format** : @x,y

The x,y coordinates are given in the input column

**Example:**


| ObjectName | Input        | Condition |
|------------|--------------|-----------|
| Browser    | @value       |           |
| Browser    | Sheet:Column |           |
| Browser    | %dynamicVar% |           | 



### pinchAt


**Description**: This function will pinch at the user-provided location.

**Input Format** :@x,y

The x,y coordinates are given in the input column

**Example:**

| ObjectName | Input        | Condition |
|------------|--------------|-----------|
| Browser    | @value       |           |
| Browser    | Sheet:Column |           |
| Browser    | %dynamicVar% |           |



### lockScreen


**Description**: This function will lock the device (bring it to the lock screen) for a given number of seconds

**Input Format** : @time in seconds


**Example:**

| ObjectName | Input        | Condition |
|------------|--------------|-----------|
| Browser    | @value       |           |
| Browser    | Sheet:Column |           |
| Browser    | %dynamicVar% |           |



### switchContext


**Description**: This function will switch context of the driver

**Input Format** : @Context to switch


**Example:**

| ObjectName | Input        | Condition |
|------------|--------------|-----------|
| Browser    | @value       |           |
| Browser    | Sheet:Column |           |
| Browser    | %dynamicVar% |           |



### launchApp


**Description**: This function will launch the application which was provided in the emulator Capabilities when creating session.


**Example:**

| ObjectName | Input        | Condition |
|------------|--------------|-----------|
| Browser    |              |           |



### installApp


**Description**: This function will install an application on the mobile device.

**Input Format** : @path of the apk or app 

**Example:**

| ObjectName | Input        | Condition |
|------------|--------------|-----------|
| Browser    | @value       |           |
| Browser    | Sheet:Column |           |
| Browser    | %dynamicVar% |           |



### hideKeyboard


**Description**: This function will hide the software keyboard .


**Example:**

| ObjectName | Input        | Condition |
|------------|--------------|-----------|
| Browser    |              |           |



### resetApp


**Description**:This function will reset the currently running application (given in emulator Capabilities) for the current session. 


**Example:**

| ObjectName | Input        | Condition |
|------------|--------------|-----------|
| Browser    |              |           |



### clear


**Description**: This function is used to clear the object's text


**Example:**

| ObjectName | Input        | Condition |
|------------|--------------|-----------|
| Object     |              |           |



### openNotifications


**Description**: This function opens the notification view in the device.


**Example:**

| ObjectName | Input        | Condition |
|------------|--------------|-----------|
| Browser    |              |           |



## Key Actions

### mobile_back


**Description**: This action is used to traverse back to the previous page.


**Example:**

| ObjectName | Input        | Condition |
|------------|--------------|-----------|
| Browser    |              |           |



### settings


**Description**:  MakThis function will press settings key [Android]


**Example:**

| ObjectName | Input        | Condition |
|------------|--------------|-----------|
| Browser    |              |           |



### search


**Description**: This function will press Search key


**Example:**

| ObjectName | Input        | Condition |
|------------|--------------|-----------|
| Browser    |              |           |



### enter


**Description**: This function will press the Enter key [Android].


**Example:**

| ObjectName | Input        | Condition |
|------------|--------------|-----------|
| Browser    |              |           |



### menu


**Description**: This function will press the Menu key [Android].



**Example:**

| ObjectName | Input        | Condition |
|------------|--------------|-----------|
| Browser    |              |           |



### home


**Description**: This function will press the Home key [Android].


**Example:**

| ObjectName | Input        | Condition |
|------------|--------------|-----------|
| Browser    |              |           |



### setKey


**Description**: This function will press the given key [Android]

**Input Format** : @AndroidKeyCode [http://appium.github.io/javaclient/io/appium/java_client/android/AndroidKeyCode.html]


**Example:**

| ObjectName | Input        | Condition |
|------------|--------------|-----------|
| Browser    | @value       |           |
| Browser    | Sheet:Column |           |
| Browser    | %dynamicVar% |           |





