---
layout: default-layout
title: License Initialization - Dynamsoft SDKs
keywords: license
description: A guide to license initialization for Dynamsoft SDKs, covering how to obtain a trial or full license and how to activate it by calling initLicense() in JavaScript, C++, Android, iOS, C#, and Python.
---

# License Initialization

This guide outlines the steps required to initialize a license for the following Dynamsoft products:

* Dynamsoft Barcode Reader
* Dynamsoft Capture Vision
* MRZ Scanner

## Obtaining a License

### Trial License

To evaluate Dynamsoft SDKs, you can request a 30-day trial license by clicking [Request a Trial License](https://www.dynamsoft.com/customer/license/trialLicense/?utm_source=docs&product=dcv).

### Full License

For production use, please [contact our sales team](https://www.dynamsoft.com/company/contact/?utm_source=docs&product=dcv) to purchase a full license.

## Activating the License

The following code snippets provide guidance on how to activate the license for your application.

<div class="sample-code-prefix template2"></div>
>- JavaScript
>- C++
>- Android
>- Objective-C
>- Swift
>- C#
>- Python
>- Java
>
```js
Dynamsoft.License.LicenseManager.initLicense("--Enter Your License Key Here--");
```
>
```cpp
int errorCode = 1;
char errorMsg[512];
errorCode = CLicenseManager::InitLicense("--Enter Your License Key Here--", errorMsg, 512);
if (errorCode != ErrorCode::EC_OK && errorCode != ErrorCode::EC_LICENSE_WARNING)
{
    cout << "License initialization failed: ErrorCode: " << errorCode << ", ErrorString: " << errorMsg << endl;
}
else
{
    CCaptureVisionRouter *cvRouter = new CCaptureVisionRouter;
    // add further processing
}
```
>
```java
LicenseManager.initLicense("--Enter Your License Key Here--", MainActivity.this, new LicenseVerificationListener() {
   @Override
   public void licenseVerificationCallback(boolean isSuccess, CoreException error) {
          if(!isSuccess){
             error.printStackTrace();
          }
   }
});
```
>
```objc
[DynamsoftLicenseManager initLicense:@"--Enter Your License Key Here--" verificationDelegate: self];
- (void)licenseVerificationCallback:(BOOL)isSuccess error:(NSError *)error{
   // Add your code to execute when license verification callback is handled.
}
```
>
```swift
DynamsoftLicenseManager.initLicense("--Enter Your License Key Here--", verificationDelegate: self)
func licenseVerificationCallback(_ isSuccess: Bool, error: Error?) {
   // Add your code to execute when license verification callback is handled.
}
```
>
```csharp
int errorCode = 1;
string errorMsg;
errorCode = LicenseManager.InitLicense("--Enter Your License Key Here--", out errorMsg);
if (errorCode != (int)EnumErrorCode.EC_OK && errorCode != (int)EnumErrorCode.EC_LICENSE_WARNING)
{
    Console.WriteLine("License initialization error: " + errorMsg);
}
else
{
    CaptureVisionRouter cvr = new CaptureVisionRouter();
    // add code for further processing
}
```
>
```python
error_code, error_msg = LicenseManager.init_license("--Enter Your License Key Here--")
if error_code != EnumErrorCode.EC_OK.value and error_code != EnumErrorCode.EC_LICENSE_WARNING.value:
    print("License initialization error: " + error_msg)
else:
    cvr_instance = CaptureVisionRouter()
    # add code for further processing
```
>
```java
try {
    LicenseError licenseError = LicenseManager.initLicense("YOUR-LICENSE-KEY");
    if (licenseError.getErrorCode() == EnumErrorCode.EC_LICENSE_WARNING) {
        System.out.println("License initialization warning: " + licenseError.getErrorString());
    }
} catch (LicenseException e) {
    System.out.println("License initialization failed: ErrorCode: " + e.getErrorCode() + ", ErrorString: " + e.getErrorString());
    return;
}
// add further processing
```