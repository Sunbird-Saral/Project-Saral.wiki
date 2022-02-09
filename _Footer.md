There is two property that are used to run the Auto Sync:

i) Auto Sync

ii) Auto Sync Frequency

## **Auto Sync**

autoSync property is a boolean type of property if it's is true then Auto Sync process will be execute else it won't be execute


when we hit (/schools/login) login API and if we get autoSync field as true then Auto Sync process will execute .

![image (1)](https://user-images.githubusercontent.com/86999055/153189247-110602b6-0fa3-405e-8819-63e6b439db96.png)
when we hit (/schools/login) login API and if we get autoSync field as false then Auto Sync processs won't execute .
![image (2)](https://user-images.githubusercontent.com/86999055/153189655-12dc658c-1704-4454-a148-62d755efd02e.png)


## **Auto Sync Frequency**

It's  basically a timer which is used to trigger autosync feature once the timer is executed.
when we hit (/schools/login) login API and if we get autoSyncFrequency field has the value then it'll be apply as timer in app side if we don't get this field then timer will be use as default

![image (1)](https://user-images.githubusercontent.com/86999055/153189327-b59f7697-710b-401d-b07b-c7a87b587d12.png)
