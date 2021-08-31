# 1. Get Started

This guide is intended for publishers who want to integrate the AntiAddictionSystem.

# 1.1 Prerequisites

- To deploy to iOS  
  - Xcode 10 or higher  
  - iOS 8.0 or higher  
  - [CocoaPods](https://guides.cocoapods.org/using/getting-started.html)  

- To deploy to Android  
  - Target Android API level 14 or higher  

- [Access to Demo](https://github.com/yumimobi/AntiAddictionSystem-Unity)

## 1.2 Download the AntiAddictionSystem Unity plugin  

The AntiAddictionSystem Unity plugin enables Unity developers to easily serve AntiAddictionSystemSDK on Android and iOS apps without having to write Java or Objective-C code. The plugin provides a C# interface for requesting ads that is used by C# scripts in your Unity project.

Use the links below to download the Unity package for the plugin or to take a look at its code on GitHub.  

[Download the Plugin](https://github.com/yumimobi/AntiAddictionSystem-Unity/releases/download/1.1.7/AntiAddictionSystem.unitypackage)    
[View Source Code](https://github.com/yumimobi/AntiAddictionSystem-Unity)  

## 1.3 Import the AntiAddictionSystem Unity plugin  
Open your project in the Unity editor.   
Select Assets > Import Package > Custom Package and find the AntiAddictionSystem.unitypackage file you downloaded.  

<img src='resources/add_custom_package.png'>

Make sure all of the files are selected and click Import.

<img src='resources/import_custom_package.png'>

## 1.4 Include the AntiAddictionSystem SDK

The AntiAddictionSystem Unity plugin is distributed with the Unity [Play Services Resolver library](https://github.com/googlesamples/unity-jar-resolver). This library is intended for use by any Unity plugin that requires access to Android specific libraries (e.g., AARs) or iOS CocoaPods. It provides Unity plugins the ability to declare dependencies, which are then automatically resolved and copied into your Unity project.

Follow the steps listed below to ensure your project includes the Atmosplay Ads SDK.

### 1.4.1 Deploy to iOS

No additional steps are required to include the AntiAddictionSystem SDK into the Unity project.

After building, open xcworkspace project.

*Note: iOS dependencies are identified using CocoaPods. CocoaPods is run as a post build process step.*  

### 1.4.2 Deploy to Android 

In the Unity editor, select `Assets > Play Services Resolver > Android Resolver > Force Resolve. The Unity Play Services Resolver library will copy the declared dependencies into the `Assets/Plugins/Android` directory of your Unity app.  
<img src='resources/force_resolve.png'>

## 1.5 Config Parametrs
### 1.5.1 Config the iOS parameters
Add the following parameters into the `info.plist`.
You can find the `info.plist` in your Xcode project.

`warning: You can contact PM for all of these IDs .`

```
    <key>gamecode</key>
    <string>123</string>
    <key>zchannelid</key>
    <string>123</string>
    <key>zkey</key>
    <string>3756116173</string>
```
### 1.5.2 Config the Android prameters
Modify the prameters in `Assets/Plugins/Android/assets/ZplayConfig.xml` file.
<img src='resources/android-setting.png'>  

`warning: For GameID, ChannelID, Zplay_SDK_KEY parameters in ZplayConfig.xml file, please contact PM for all of these IDs.`

# 2 Integration
## 2.1 Create AntiAddictionSDK object

```c#
using System;
using UnityEngine;
using AntiAddictionSystem.Api;
using UnityEngine.UI;

public class AntiAddictionDemoScript : MonoBehaviour
{


AntiAddictionSDK antiAddictionSDK;

  void Start() 
  {
    antiAddictionSDK = new AntiAddictionSDK();
    antiAddictionSDK.OnPrivacyPolicyShown += HandlePrivacyPolicyShown;
    antiAddictionSDK.OnUserAgreesToPrivacyPolicy += HandleUserAgreesToPrivacyPolicy;
    antiAddictionSDK.OnLoginSuccess += HandleLoginSuccess;
    antiAddictionSDK.OnLoginHasBeenShown += HandleLoginHasBeenShown;
    antiAddictionSDK.OnLoginHasBeenDismissed += HandleLoginHasBeenDismissed;
    antiAddictionSDK.OnLoginFail += HandleLoginFail;
    antiAddictionSDK.OnSwitch += HandleSwitch;
    antiAddictionSDK.OnUserAuthVcHasBeenShown += HandleUserAuthVcHasBeenShown;
    antiAddictionSDK.OnUserAuthSuccess += HandleUserAuthSuccess;
    antiAddictionSDK.OnWarningHasBeenShown += HandleWarningHasBeenShown;
    antiAddictionSDK.OnUserClickLoginButton += HandleUserClickLoginButton;
    antiAddictionSDK.OnUserClickQuitButton += HandleUserClickQuitButton;
    antiAddictionSDK.OnUserClickConfirmButton += HandleUserClickConfirmButton;
    antiAddictionSDK.OnLoginFail += HandleLoginFail;
    antiAddictionSDK.OnLogoutCallback += HandleLogoutCallback;
    antiAddictionSDK.OnCanPay += HandleCanPay;
    antiAddictionSDK.OnProhibitPay += HandleProhibitPay;
  }
#region AntiAddiction callback handlers
 // Privacy policy callback   
    // Tells the delegate that a privacy policy view has been shown.
    public void HandlePrivacyPolicyShown(object sender, EventArgs args)
    {
        print("AntiAddiction---HandlePrivacyPolicyShown");
    }
    // Tells the delegate that the user has been agreed the private policy.
    public void HandleUserAgreesToPrivacyPolicy(object sender, EventArgs args)
    {
        print("AntiAddiction---HandleUserAgreesToPrivacyPolicy");
    }

// Login callback
    // Tells the delegate that user login success.
    public void HandleLoginSuccess(object sender, LoginSuccessEventArgs args)
    {
        String zplayId = args.Message;
        print("AntiAddiction---HandleLoginSuccess: " + zplayId);
    }

    // Tells the delegate that a login view has been shown.
    public void HandleLoginHasBeenShown(object sender, EventArgs args)
    {
        print("AntiAddiction---HandleLoginHasBeenShown");
    }

    // Tells the delegate that a login view has been dismissed.
    public void HandleLoginHasBeenDismissed(object sender, EventArgs args)
    {
        print("AntiAddiction---HandleLoginHasBeenDismissed");
    }

    // Tells the delegate that user login failed.
    public void HandleLoginFail(object sender, EventArgs args)
    {
        print("AntiAddiction---HandleLoginFail");
    }

    // User clicks the switch account button, please guide the user to switch account
    public void HandleSwitch(object sender, EventArgs args)
    {
        print("AntiAddiction---HandleSwitch");
    }

// Auth callback
    // Tells the delegate that an auth view has been shown.
    public void HandleUserAuthVcHasBeenShown(object sender, EventArgs args)
    {
        print("AntiAddiction---HandleUserAuthVcHasBeenShown");
    }
    // Tells the deledate that user auth success.
    public void HandleUserAuthSuccess(object sender, EventArgs args)
    {
        print("AntiAddiction---HandleUserAuthSuccess");
    }

// Warning view callback
// You should listen to the following callbcaks and modify your app's UI logic.
    // Tells the delegate that an warning view has been shown.
    public void HandleWarningHasBeenShown(object sender, EventArgs args)
    {
        print("AntiAddiction---HandleWarningHasBeenShown");
    }
    // Users cannot purchase in guest mode, so SDK will present a warning view.
    // when user click the login button in warning view, you should show the login view.
    // User can close the login view and continue the game.
    public void HandleUserClickLoginButtonInPayment(object sender, EventArgs args)
    {
        print("AntiAddiction---HandleUserClickLoginButtonInPayment");
    }

    // [Important] Receive this callback means the user has been in the game as a guest for a long time
    // [Important] SDK pops up a pop-up window for users to log in to continue or exit the game
    // [Important] The game should requires the user to log in, and the APP should handle the logic that the user cannot continue the game without login.
    public void HandleUserClickLoginButtonInNoTimeLeft(object sender, EventArgs args)
    {
        print("AntiAddiction---HandleUserClickLoginButtonInNoTimeLeft");
    }
    // Tells the delegate that user click the quit button in warning view.
    public void HandleUserClickQuitButton(object sender, EventArgs args)
    {
        print("AntiAddiction---HandleUserClickQuitButton");
    }

    // Tells the delegate that user click confirm button in warning view.
    public void HandleUserClickConfirmButton(object sender, EventArgs args)
    {
        print("AntiAddiction---HandleUserClickConfirmButton");
    }
    
// Tells the delegate that user login out.
    public void HandleLogoutCallback(object sender, EventArgs args)
    {
        print("AntiAddiction---HandleLogoutCallback");
    }

// Payment callback
    // Tells the delegate user can purchase in your app.
    public void HandleCanPay(object sender, EventArgs args)
    {
        print("AntiAddiction---HandleCanPay");
    }
    // Tells the delegate user can't purchase in your app.
    public void HandleProhibitPay(object sender, EventArgs args)
    {
        print("AntiAddiction---HandleProhibitPay");
    }

#endregion
}
```  

## 2.2 Show privacy policy
Call this method when the app start.
Make sure you call this method every time what app start.

```c#
if (antiAddictionSDK != null)
{
    antiAddictionSDK.ShowPrivacyPolicyView();
}
```  

## 2.3 Login API

<span style="color:rgb(150,0,0);">
<b>Warning:</b> The application must choose one of the following login methods to log in. After login success, the anti-addiction SDK will automatically pop up the user real-name authentication interface. We provide 4 login api as the following.
</span>

#### 2.3.1 Anti Addiction SDK login UI
`If your APP has no login function and no login interface, use the login function of the anti-addiction SDK to call this interface.`

You only need to monitor `HandleLoginSuccess ()`, `HandleLoginFail ()` to determine whether the user has logged in successfully, and then execute the application logic.

```c#
if (antiAddictionSDK != null)
{
    antiAddictionSDK.ShowLoginViewController();
}
```

#### 2.3.2 Login with username and password
`If your APP has a login UI, just use our login interface`

If the application uses the login interface designed by yourself. You can pass the account and password to the anti-addiction SDK by the following interface.

You only need to monitor `HandleLoginSuccess ()`, `HandleLoginFail ()` to determine whether the user has logged in successfully, and then execute the application logic.

```c#
if (antiAddictionSDK != null)
{
    //username：account
    //password：password
    antiAddictionSDK.LoginWithUserName(username, password);
}
```

#### 2.3.3 Login with third-party SDK
`If your APP has access to WeChat SDK, QQ SDK, or the other SDK, you need to call this interface.`

After login with Wechat or QQ, you can get one unique user ID.
Then pass the unique ID to anti-addiction SDK by the following interface.

You should monitor `HandleLoginSuccess ()`, `HandleLoginFail ()` to determine whether the user has logged in successfully, and then execute the application logic.

```c#
if (antiAddictionSDK != null)
{   
    //token: unique id return by other SDK
    //otherID: unique id return by other SDK
    //platformName: contact PM for this parameter
    antiAddictionSDK.LoginWithPlatformToken(token, otherID, platformName);
}
```

#### 2.3.4 Login with Zplay SDK
If you use the SDK developed by Zplay, you can get a ZplayID after login.
Pass the ZplayID to anti-addiction SDK.

You should monitor `HandleLoginSuccess ()`, `HandleLoginFail ()` to determine whether the user has logged in successfully, and then execute the application logic.

```c#
if (antiAddictionSDK != null)
{
    //zplayID: return by zplay sdk.
    antiAddictionSDK.LoginWithZplayID(zplayID);
}
```

## 2.4 Real-name authentication in the tourist mode 
Before Login success, user is in tourist mode.
In this mode, you can show the auth view by following interface.

```c#
if (antiAddictionSDK != null)
{
    antiAddictionSDK.ShowUserAuthenticationViewController();
}
```

## 2.5 Login out
If user can change account in your app, you should call the following interface before account changing.

```c#
if (antiAddictionSDK != null)
{
    antiAddictionSDK.LoginOut();
}
```

## 2.6 Payment API
According to Chinese regulations, there is a limit on the single payment amount and the cumulative monthly payment amount of minors in the game. 
So before user payment, the interface  `CheckNumberLimitBeforePayment()` needs to be called. 

If the user pays successfully, you should call `ReportNumberAfterPayment()`.

#### 2.6.1 Check if this user purchase can be paid

You should listen `HandleCanPay()`,`HandleProhibitPay()`.

```c#
if (antiAddictionSDK != null)
{
    // payNumber: Payment amount, Unit penny
    antiAddictionSDK.CheckNumberLimitBeforePayment(payNumber);
}
```

#### 2.6.2 Report to anti-AddictionSDK after user pays successfully

```c#
if (antiAddictionSDK != null)
{   
    // payNumber: Payment amount, Unit penny
    antiAddictionSDK.ReportNumberAfterPayment(payNumber);
}
```

## 2.7 Other API
#### 2.7.1 Get user login status

```c#
if (antiAddictionSDK != null)
{
    // 0: Unknow
    // 1: tourist mode 
    // 2: regular user
    string loginStatus = antiAddictionSDK.GetUserLoginStatus();
}
```

#### 2.7.2 Get user auth status

```c#
if (antiAddictionSDK != null)
{
    // 0: unknow
    // 1: adult
    // 2: Under 18
    string userAuthenticationIdentity = antiAddictionSDK.GetUserAuthenticationIdentity() + "";
}
```

#### 2.7.3 Application will enter background
Only call this api in android.

<span style="color:rgb(255,0,0);">
<b>Warning:</b>  
Call the following api when application will enter background.
</span>

```c#
if (antiAddictionSDK != null)
{
    antiAddictionSDK.GameOnPause();
}
```

#### 2.7.4 Application will enter foreground
Only call this api in android.

<span style="color:rgb(255,0,0);">
<b>Warning:</b>  
Call the following api when application will enter foreground.
</span>

```c#
if (antiAddictionSDK != null)
{
    antiAddictionSDK.GameOnResume();
}
```

