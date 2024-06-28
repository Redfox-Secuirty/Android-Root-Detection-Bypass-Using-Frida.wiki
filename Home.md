This is a continuation of the previous blog post – see [SSL Pinning Bypass for Android Apps](https://redfoxsec.com/blog/ssl-pinning-bypass-for-android-apps/). If you haven’t already, please go check it out. Assuming you’ve set up Frida, we can proceed further to bypass Android root detection using Frida. 

# **What is a rooted Android device?**
 
Android rooting is a technique that allows one to easily gain unrestricted access to the system files. Access here means – being able to change, delete, or modify things as needed. In IOS, this is equivalent to JAIL Breaking. It gives the ability to modify the device’s software code or install other software that the manufacturer would not normally allow for good mobile security reasons. Rooting can provide significant advantages over a standard Android device, but gaining access to sensitive files can cause a variety of issues for both the user and the Android device. 

## **What is Android Root Detection Bypass?**
 
When creating an application, developers include a root detection mechanism to prevent users from using it on a rooted Android device. When a user attempts to install an application, it generates an error message and refuses to allow the application to be installed on a rooted device. During the root bypass, we make changes to the code that prevent the application from closing, resulting in the running of the application on a rooted Android device. So, to accomplish this, we will first install Frida and then bypass the root detection. 

## **What do we need?** 

> * Rooted device or Emulator 

> * Platform-tools 

> * Frida Packages for Python 

> * InsecureBankv2 app

We have already installed the first three (see [SSL Pinning Bypass for Android Apps](https://redfoxsec.com/blog/ssl-pinning-bypass-for-android-apps/)) so let’s start with the “InsecureBankv2” application.

> * **InsecureBankV2**

Dinesh Shetty (creator) has created the [InsecureBankv2](https://github.com/dineshshetty/Android-InsecureBankv2) Android application. The purpose of this vulnerable Android application is to teach developers and security enthusiasts about Android vulnerabilities by testing a purposefully vulnerable Android application. 

First, we need to setup the AndroLab Sever. For that we need to clone or download the application from the GitHub [repository](https://github.com/dineshshetty/Android-InsecureBankv2) to our machine. Then, open the folder AndroLabServer.

![image](https://github.com/Redfox-Secuirty/Android-Root-Detection-Bypass-Using-Frida/assets/173128884/97e80c2f-e29f-4efe-b364-f7297efe5be1)

Use pip to install the prerequisites. Run the following command: 

`pip install -r requirements.txt`
 
After installing the prerequisites, we will start the HTTP server. Issue the following command:

`python app.py`

![image](https://github.com/Redfox-Secuirty/Android-Root-Detection-Bypass-Using-Frida/assets/173128884/7879713d-ddcd-4c59-a619-c55e30c5b88c)

Note that app.py will host the server on by default on port 8888. Next, connect to the emulator with Android Debug Bridge (ADB) and install the InsecureBankv2 application using the relevant APK file.

`adb connect "your-host-only-ip-address" `
`adb install InsecureBankv2.apk` 

The application icon appears on the emulator after it has been successfully installed. 

![image](https://github.com/Redfox-Secuirty/Android-Root-Detection-Bypass-Using-Frida/assets/173128884/7077c055-5a25-47a1-a9d9-049665a5f5de)

The final step is to launch the app and navigate to the IP address and port where the AndroLab server is running. In this case, we’ll punch in the IP address of the machine’s host-only network adapter, as well as port 8888. 

![image](https://github.com/Redfox-Secuirty/Android-Root-Detection-Bypass-Using-Frida/assets/173128884/c2f5fe85-2af2-42f6-9d85-5730737adee6)

The network preferences setting will be successfully configured after you click submit. We can try logging in with incorrect and correct credentials to see if the app is connected to the server. When we attempt to login, the following output is generated, indicating that the app is communicating with the AndroLab server. 

![image](https://github.com/Redfox-Secuirty/Android-Root-Detection-Bypass-Using-Frida/assets/173128884/17431043-9524-465d-970c-fd5ecf4df87a)

Try to login with the correct credentials i.e., jack/Jack@123$. We can see that this is “Rooted Device!!”.

![image](https://github.com/Redfox-Secuirty/Android-Root-Detection-Bypass-Using-Frida/assets/173128884/0f5880c9-c464-4f82-abfc-3085559a34cd)

All Hail Frida!

Now that we’ve installed the application in the [Genymotion](https://www.genymotion.com/download/) android emulator, we can easily connect to the Frida server via the command line. We’ll use the following command to list all the processes that are currently running. 

`frida-ps –U`

![image](https://github.com/Redfox-Secuirty/Android-Root-Detection-Bypass-Using-Frida/assets/173128884/b907a7f2-b41f-48fa-8bc4-2d899980a9c6)

By using the following command, we can list all the installed application processes and find our test application along with its binary. 

`frida-ps –Uai` 

![image](https://github.com/Redfox-Secuirty/Android-Root-Detection-Bypass-Using-Frida/assets/173128884/cb89e7f0-0da0-4954-8701-0d0715580a93)

## **Injection Script ([fridantiroot.js](https://codeshare.frida.re/@dzonerzy/fridantiroot/)) For Root Bypass**

Below, we can see that if any suspicious package or system change is detected, the variable “isrooted” will return true, which will prevent the application from running when root access is detected, and if the value is returned as false, the application is allowed to run because root access is not detected.

![image](https://github.com/Redfox-Secuirty/Android-Root-Detection-Bypass-Using-Frida/assets/173128884/6a92800b-4dbf-418a-a633-d2c1f6a5a38e)

In the JS script below, we will try to force the value “isrooted” in the code above to be returned as false, causing the application to believe it is running on a non-rooted device. As a result, the application will now run on a rooted device.

![image](https://github.com/Redfox-Secuirty/Android-Root-Detection-Bypass-Using-Frida/assets/173128884/c69745ea-f68f-48cd-929e-04326c0406b6)

To inject into the target application, we’ll need to download the injection script from this [link here](https://codeshare.frida.re/@dzonerzy/fridantiroot/) and rename the script name to fridantriroot.js and push it onto the device..  

Step 1) We are using the fridantiroot.js script to disable pinning on the target application. To push the fridantiroot.js script onto the device, copy it to the adb folder and run the following command: 

`//adb push <path_to_ fridantiroot.js _folder> /data/local/tmp  `
`adb push "D:\Android Testing\platform-tools\fridantiroot.js" /data/local/tmp`

![image](https://github.com/Redfox-Secuirty/Android-Root-Detection-Bypass-Using-Frida/assets/173128884/baa2f729-601c-41be-9582-46c23bb2fecf)

Step 2) Run the following command on the device to start the frida-server: 

`adb shell /data/local/tmp/frida-server &` 

![image](https://github.com/Redfox-Secuirty/Android-Root-Detection-Bypass-Using-Frida/assets/173128884/2561bc1d-f466-4605-b41c-2e6a4065a887)

This starts Frida on the device. 

Step 3) Inject the fridantiroot.js script into the target application.

Finally, we’ll use the following command to inject the fridantiroot.js script into the native application:

`//frida -U -f <your_application_package_name> -l <path_to_fridantiroot.js_on_your_computer> --no-paus `
`frida -U -f com.android.insecurebankv2 -l D:\Android Testing\platform-tools\fridantiroot.js --no-paus` 

![image](https://github.com/Redfox-Secuirty/Android-Root-Detection-Bypass-Using-Frida/assets/173128884/40b182d6-e8ef-42bc-9f26-6e22cc580c51)

Now if we log in again in the application we see this – “Device not Rooted!!”. That’s it! We got around the root validations! 

![image](https://github.com/Redfox-Secuirty/Android-Root-Detection-Bypass-Using-Frida/assets/173128884/d1334c13-69c6-44fb-8ddc-e844603d6fea)

### **TL;DR – https://youtu.be/O8jC6aOGyEY**

By partnering with Redfox Security, you’ll get the best security and technical skills required to execute an effective and thorough penetration test. Our offensive security experts have years of experience assisting organizations in protecting their digital assets through [penetration testing services](https://redfoxsec.com/services/). To schedule a call with one of our technical specialists, call 1-800-917-0850 now.

[Redfox Security](https://redfoxsec.com/) is a diverse network of expert security consultants with a global mindset and a collaborative culture. If you are looking to improve your organization’s security posture, [contact us](https://redfoxsec.com/contact-us/) today to discuss your security testing needs. Our team of security professionals can help you [identify vulnerabilities and weaknesses in your systems and provide recommendations to remediate them](https://redfoxsec.com/services/).

“Join us on our journey of growth and development by signing up for our comprehensive [courses](https://training.redfoxsec.com/).“