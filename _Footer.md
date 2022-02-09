There is two property that are used to run the Auto Sync:

i) Auto Sync

ii) Auto Sync Frequency

## **Auto Sync**

autoSync property is a boolean type of property if it's is true then Auto Sync process will be execute else it won't be execute


when we hit (/schools/login) login API and if we get autoSync field as true then Auto Sync process will execute .

{

    "school" : {

        "storeTrainingData" : true,

        "name" : "Dummy school 4",

        "schoolId" : "u002",

        "state" : "up",

        "autoSynch" : true,

        "autoSynchFrequency" : 9000

    }

}

when we hit (/schools/login) login API and if we get autoSync field as false then Auto Sync processs won't execute .

{

    "school" : {

        "storeTrainingData" : true,

        "name" : "Dummy school 4",

        "schoolId" : "u002",

        "state" : "up",

        "autoSynch" : false,

        "autoSynchFrequency" : 9000

    }

}

## **Auto Sync Frequency**

It's  basically a timer which is used to trigger autosync feature once the timer is executed.
when we hit (/schools/login) login API and if we get autoSyncFrequency field has the value then it'll be apply as timer in app side if we don't get this field then timer will be use as default


{

    "school" : {

        "storeTrainingData" : true,

        "name" : "Dummy school 4",

        "schoolId" : "u002",

        "state" : "up",

        "autoSynch" : true,

        "autoSynchFrequency" : 9000

    }

}

