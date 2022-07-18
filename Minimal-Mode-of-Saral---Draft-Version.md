# MINIMAL MODE
For non-academic use cases we don't have class ,section , exam and absent/present hierarchy for those cases we have minimal mode . With minimal setup user will be able to scan the data. In backend we have **isMinimalMode** flag when this flag is true then only we will be in minimal mode . Roi for minimal mode will have class and subject as 0 .

**ROI EXAMPLE **<br/>
For minimal mode ROI is saved in db . <br/>
URL: $BASEURL/roi/:examId <br/>
{<br/>
  _id: 6295fd95f17ecc17a868c284, <br/>
  subject: '0', <br/>
  classId: '0', <br/>
  type: 'water level',<br/>
  roi: {<br/>
    layout: {<br/>
      version: '1.0',<br/>
      name: 'ANY1S30QMULTICHOICE Exam Sheet Form',<br/>
      threshold: [Object],<br/>
      cells: [Array]<br/>
    }<br/>
  },<br/>
  state: 'mp',<br/>
  roiId: '27',<br/>
  createdAt: 2022-05-31T11:35:49.135Z,<br/>
  updatedAt: 2022-05-31T11:35:49.135Z,<br/>
  __v: 0<br/>
}

**SCAN SCREEN PAGE**:  In minimal mode after sunbird branding logo we will directly land to scan screen page . Scan screen page will contain ROI type, scan and saved count details . If we will not select any layout from dropdown it will not allow you to scan the sheet and will not show any value in scan and saved count . Save all scan button is used to save the scan data into backend .

![image](https://user-images.githubusercontent.com/90024951/169033096-34474110-898d-474e-a75f-254e0bca39c3.png) <br/>

**Scan Count**: Scan count contains the count of data which is stored in local storage . <br/>
![image](https://user-images.githubusercontent.com/90024951/169039931-63f27468-a626-4b22-a8a1-b46ead5fde29.png) <br/>

![image](https://user-images.githubusercontent.com/90024951/169036029-f4e949d3-890a-4530-93e2-6e77ca7e2e08.png) <br/>

**Save Count**: Saved count contains the count of data which is stored in backend . <br/>
![image](https://user-images.githubusercontent.com/90024951/169039607-2065c8b2-1e40-4607-9eb2-c80b7036ec7e.png) <br/>

**PROFILE MENU**: Saral App has profile menu feature and it has below menu options. This feature is available from `v1.5.0` release.
![image](https://user-images.githubusercontent.com/90024951/169035007-604c7b44-6c0c-409b-ace8-1525fcaaad4b.png) <br/>

**SHARE APP DATA **: This feature is useful to troubleshoot issues with Saral App captured data and backend sync-up issues. Users can share this info with the support team directly for troubleshooting issues.<br/>
![image](https://user-images.githubusercontent.com/90024951/169042804-a2606835-1d81-4262-a900-215954a9a167.png) <br/>


# Minimal mode configuration
fetch exam array data from the `http://..../fetchStudentsandExamsByQuery` api by sending the body data as  

`data: {
    "classId":"0",
     "section":"0"
}`

once the api hit we will get the exams array this can have more than one exam. within the exam array there is an property type which is use to show in dropdown menu at app side.

once we select any option from the dropdown we will get exam id from exams array using that exam id we will fetch roi
`http://..../roi/{examId}`
![image](https://user-images.githubusercontent.com/86999055/179516562-4aea83bf-3780-46b0-a791-a53baf3b387d.png)



# Regular mode configuration

fetch exam array data from the `http://..../fetchStudentsandExamsByQuery` api by sending the body data as
` data: {
    "classId":"2",
    "section":"D"
}`

once the exam data fetched  we will get exam id from exams array using that exam id we will fetch roi
`http://..../roi/{examId}`

directly it will load the roi according to examId


![image](https://user-images.githubusercontent.com/86999055/179516637-7c6ea211-6401-4171-aa00-b5a764d6c15a.png)


