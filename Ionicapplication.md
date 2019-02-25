Lab Report-4

Student 1: Rahul Dhamerla – 16282037 Student-2: Teja Devarapalli - 16282634

Assignment:
1. The application should have a login and registration pages.
2. The application should be a mashup of two APIs.
3. Write three test cases with Karma.


Requirements:
Nodejs,Angular, Ionic angular, Ionic cli.

1. Creating an ionic project by following the below commands.
On placing command prompt in the project directory.
command to create a ionic project: ionic start appname tabs blank sidemenu
Please use the below commands.
 ionic cordova platform add android
 ionic build android
 ionic cordova run android

On running the above commands we have encountered few errors:
Which can be rectified by using (jdk)Java 8 version >161. As cordova is not detecting java 11.
and also include java class_path in the environmental variables.

Ionic tabs:
![](https://raw.githubusercontent.com/rahuldhar123/ionicapps/master/screenshots/Loginpage.PNG)


**login.html**
![](https://raw.githubusercontent.com/rahuldhar123/ionicapps/master/screenshots/login_html.png)
**login.ts**
![](https://raw.githubusercontent.com/rahuldhar123/ionicapps/master/screenshots/login_ts.png)
**register.html**
![](https://raw.githubusercontent.com/rahuldhar123/ionicapps/master/screenshots/register_html.PNG)
**register.ts**
![](https://raw.githubusercontent.com/rahuldhar123/ionicapps/master/screenshots/register_ts.PNG)
**main.html**
![](https://raw.githubusercontent.com/rahuldhar123/ionicapps/master/screenshots/main_html.png)
**main.ts**
![](https://raw.githubusercontent.com/rahuldhar123/ionicapps/master/screenshots/main_ts.png)

Test cases:

1. Checked the Login with different password. Login unsuccessfull.
2. Registering the user leaving the registration fields. Registeration was unsuccessfull.
3. Mail Id was not in the form of email. But the able to login. Bug found.

Output:
**loginpage**
![](https://raw.githubusercontent.com/rahuldhar123/ionicapps/master/screenshots/Loginpage.PNG)
**registerpage**
![](https://raw.githubusercontent.com/rahuldhar123/ionicapps/master/screenshots/Registeration_successfull.PNG)
**home page**
https://raw.githubusercontent.com/rahuldhar123/ionicapps/master/screenshots/home'.PNG
**output**
![](https://raw.githubusercontent.com/rahuldhar123/ionicapps/master/screenshots/home_page_output.PNG)
**logout**
![](https://raw.githubusercontent.com/rahuldhar123/ionicapps/master/screenshots/logout.PNG)

