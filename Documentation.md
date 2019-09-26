# Sprint Mobile App Automation Test Documentation

## 1. Tools

* 1. Appium
* 2. TestNG
* 3. Device / Device Simulator
* 4. ALLURE
* 5. MAVEN
* 6. IntelliJ IDEA
* 7. GITHUB
* 8. Jenkins

## 2. MAVEN Dependencies
```
testng 6.14.3        (TestNG)
java-client 7.0.0    (Appium)
extentreports 2.41.2 (Extent)
allure-testng 2.12.0 (ALLURE)
log4j 1.2.17
slf4j-api 1.7.25
slf4j-simple 1.7.25
freemarker 2.3.28
zip4j 1.3.2
```

## 3. Test case scripts folder structure
```
Project
      - allure-results
      - testng
      - src – main – java
	  - Android_Base
	  - app
	  - Data
	  - Listeners
	  - Util
	  - SPRCOM_XXXXX
```

## 4. Common setting

### 4.1 Simulator settings
#### (1) Android
Android device simulator could be created by ANDROID STUDIO. (Video Attachment only support 28+ version of the android device system)

#### (2) iOS
Download and install Xcode which includes the iOS device and versions of iOS.

### 4.2 LISTENERS - TestNG
Use Listeners can print info of test start, finish, pass and skip to let the tester know the status of the whole testing progress.

#### Examples
* 1. `onStart`
```java
    public void onStart(ITestContext iTestContext) {
        System.out.println("LISTENER: onStart Test - " + iTestContext.getName());
    }
```
When the test begin, the listener will print information.

* 2. `onTestFailure`
```java
    public void onTestFailure(ITestResult iTestResult)
    {
        ITestContext context = iTestResult.getTestContext();
        System.out.println("LISTENER: Test failed ... " + iTestResult.getName() + " --- " + context) ;
    }
```
Listener will print information when test failed.

### 4.3 ALLURE Add Attachment
The attachments can be shown in the result page
* 1. Text attachment adding
```java
    @Attachment(value = "IMPORTANT Message", type = "text/plain")
    public static String saveTextLog_Allure(String message) {
        return message;
    }
```
* 2. Screenshot attachment adding
```java
    @Attachment(value = "Auto Screenshot", type = "image/png")
    public static byte[] saveScreenshotPNG_Allure(IOSDriver driver) {
        return ((TakesScreenshot)driver).getScreenshotAs(OutputType.BYTES);
    }
```
* 3. Video attachment adding
```java
    @Attachment(value = "Video Attachment", type = "video/mp4")
    public static byte[] saveH264_Allure_Video(String videoClip) {
        return Base64.decodeBase64(videoClip);
    }
```
### 4.4 APP file using
Put the files under the `app` folder for using



## 5. Script class methods
> Project - src - main - java - Util - iOS_Driver_Methods

### 5.1 ELEMENT FIND - iOS
Almost all the testing cases relate to the element finding and then do the tap, scroll, typing, etc. 

#### `findElementByAccessibilityId` & `findElementsByAccessibilityId` APPIUM iOS Driver
Find element by using the element "accessibility ID" if it has.
* 1. Method - `findByAccessibilityID_Click`
<br /> Click the element
* 2. Method - `findByAccessibilityID_SendKey`
<br /> Type in the element, usually the element is text box or field
* 3. Method - `findByAccessibilityID_Clear`
<br /> Clear the element
* 4. Method - `findByAccessibilityID_GetText`
<br /> Get text of the element
* 5. Method - `findByAccessibilityID_Enable`
<br /> Check the status of element is enable(true) or disable(false)
* 6. Method - `findByAccessibilityID_Counts`
<br /> Check how many elements with same accessibility id
* 7. Method - `findByAccessibilityID_Exist`
<br /> Check the element existence.

#### `findElementByClassName` APPIUM iOS Driver
Find element by using the element "type"
* 1. Method - `findByClassType_Click`
<br /> Click the element
* 2. Method - `findByClassType_SendKey`
<br /> Type in the element, usually the element is text box or field
* 3. Method - `findByClassType_Clear`
<br /> Clear the element
* 4. Method - `findByClassType_Exist`
<br /> Check the element existence.

#### `findElementByName` APPIUM iOS Driver
Find element by using the element "name"
* 1. Method - `findByName_Click`
<br /> Click the element
* 2. Method - `findByName_SendKey`
<br /> Type in the element, usually the element is text box or field
* 3. Method - `findByName_Clear`
<br /> Clear the element
* 4. Method - `findByName_Exist`
<br /> Check the element existence.

#### `findElementById` APPIUM iOS Driver
Find element by using the element "id"
* 1. Method - `findByID_Click`
<br /> Click the element
* 2. Method - `findByID_SendKeys`
<br /> Type in the element, usually the element is text box or field
* 3. Method - `findByID_Exist`
<br /> Check the element existence.

#### `findElementByXPath` APPIUM iOS Driver
Find element by using the element "Xpath"
* 1. Method - `findByValueXpath_Click`
<br /> Click the element
* 2. Method - `findByValueXpath_Exist`
<br /> Check the element existence.

#### `TouchAction` APPIUM iOS Driver
Find element by using the element "Coord"
* 1. Method - `findByCoord_Click`
<br /> Click the element

#### `TouchAction` APPIUM iOS Driver Scroll Down
* 1. Method - `findByPoint_ScrollDown`
<br /> Find elements by using the accessibility id and touch action or use point X, Y to scroll down and up

### 5.2 ELEMENT FIND - Android

#### `findElementById` & `findElementsById` APPIUM Android Driver
Find element by using the element "resource id" if it has.
* 1. Method - `findByResourceID_Click`
<br /> Click the element
* 2. Method - `findByResourceID_SendKey`
<br /> Type in the element, usually the element is text box or field
* 3. Method - `findByResourceID_Clear`
<br /> Clear the element
* 4. Method - `findByResourceID_GetText`
<br /> Get text of the element
* 5. Method - `findByResourceID_Enable`
<br /> Check the status of element is enable(true) or disable(false)
* 6. Method - `findByResourceID_Counts`
<br /> Check how many elements with same accessibility id
* 7. Method - `findByResourceID_Exist`
<br /> Check the element existence.

#### `findElementsByClassName` APPIUM Android Driver
Find element by using the element "name"
* 1. Method - `findByClassType_Click`
<br /> Click the element

#### `findElementByAndroidUIAutomator` APPIUM iOS Driver
Find element by using the element "text"
* 1. Method - `findByAndroidUIAutomator_Click`
<br /> Click the element
* 2. Method - `findByAndroidUIAutomator_Exist`
<br /> Check the element existence.
* 3. Method - `findByAndroidUIAutomator_Counts`
<br /> Check how many elements with same text

#### `findElementByXPath` APPIUM Android Driver
Find element by using the element "Xpath"
* 1. Method - `findByValueXpath_Click`
<br /> Click the element

#### `TouchAction` APPIUM Android Driver
Find element by using the element "Coord"
* 1. Method - `findByCoord_Click`
<br /> Click the element

### 5.3 Assert Fail
Assert fail and back to the main for preparing the next test.

### 5.4 Fail Message
Show the fail message to the allure result page.







