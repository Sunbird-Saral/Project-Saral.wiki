**App Force Update:**

> App force updates when a new version of the app is available in the play store.

1) An flag in the backend configuration with "isAppForceUpdateEnabled".

```javascript

{
    "name": "Dummy school 1",
    "schoolId": "u001",
    "password": "tarento@123",
    "state": "up",
    "autoSync": false,
    "autoSyncFrequency": 600000,
    "storeTrainingData": true,
    "tags": true,
    "supportEmail": "abc@gmail.com , xyz@gmail.com",
    "offlineMode": true,
    "isAppForceUpdateEnabled": true

  }
```


2) If the isAppForceUpdateEnabled flag is true then app force update feature will be triggered.
3) If the play store's app has a new version then in app there would an alert populate which shows user an alert message to force update app.

![appForceUpdate](https://user-images.githubusercontent.com/86999055/203745089-11a24f18-69f6-4f22-805a-35439de93ed0.jpg)

4) If there is any error occurred while populating alert message of app force update . We have support logs which will have failure logs. 
5) Multiple users on the same device- Data should not loose when we do force update.
