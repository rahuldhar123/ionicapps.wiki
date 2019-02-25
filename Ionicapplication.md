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

**login.html**

**login.ts**

**register.html**

**register.ts**

**main.html**

**main.ts**


Test cases:




Output:
