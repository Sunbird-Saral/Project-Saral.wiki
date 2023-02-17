<h2> TFLite model download from firebase instead of packaging in the app:</h2>

We need an account of firebase to publish and download Tflite model. first create an account on firebase on given link

https://console.firebase.google.com/


**<h2>Enter project name:</h2>**
![image](https://user-images.githubusercontent.com/86999055/219564545-a683e2da-de2c-4220-b5ac-8507a67b7516.png)


**<h2>Press on Continue button:</h2>**
![image](https://user-images.githubusercontent.com/86999055/219564777-9397ff20-3fc0-4188-bf0c-b98d0cb78363.png)


**<h2>Select Account to continue:</h2>**
![image](https://user-images.githubusercontent.com/86999055/219565005-f4c80172-5942-4394-9278-3fb0869c55aa.png)


**<h2>Press on continue button:</h2>**
![image](https://user-images.githubusercontent.com/86999055/219565504-96c26df1-3209-449b-8dca-c63b876ac9b2.png)


**<h2>Click on Android:</h2>**
![image](https://user-images.githubusercontent.com/86999055/219565731-558275d4-c706-464d-8986-b900b2a7606f.png)


**<h2>Add package name which will get from android/app/build.gradle file then once added package name click on Register button: </h2>**
![image](https://user-images.githubusercontent.com/86999055/219566066-2efeff4e-c7de-49a9-aec8-15144927968e.png)


**<h2>Download Service json file:</h2>**
![image](https://user-images.githubusercontent.com/86999055/219566913-41dec391-daa4-4de1-99b7-3ccde55e6f2b.png)

add this Service json file into android/app within app folder paste service json file

**<h2>Do not add this dependency which is already added in project:</h2>**
![image](https://user-images.githubusercontent.com/86999055/219567790-1036a5e8-16b0-476f-a62f-4255388ef525.png)


**<h2>Press continue button:</h2>**
![image](https://user-images.githubusercontent.com/86999055/219568013-bedeec92-0126-4181-a81c-c4a5b22c7b6d.png)



<h3>Add Remote Config in Firebase</h3>

**<h2> Press on Remote Config</h2>**
![image](https://user-images.githubusercontent.com/86999055/219568775-2bc002cd-285c-4307-85cd-097b4ceb2a83.png)


**<h2> Press on Create Configuration </h2>**
![image](https://user-images.githubusercontent.com/86999055/219568999-77e6ba84-3779-4fa9-b79b-458df52d7ae8.png)


**<h2> Add this field to and save it:</h2>**
![image](https://user-images.githubusercontent.com/86999055/219569221-d7a2c80b-f75d-434f-8d05-cc4cea7cc0b6.png)


**<h2> Click on Publish Changes </h2>**
![image](https://user-images.githubusercontent.com/86999055/219569378-c268220d-c772-4b83-a498-cad0afbb489b.png)

