# Handwritten Alphanumeric model

### Iteration 1:
Model trained and inference on - Existing dataset\
Model accuracy achieved - 99.80%

Model inference on - NIST dataset (unseen dataset)\
Model accuracy achieved - 62.70%

**Average accuracy across all datasets - 81.25%**\
Reasoning - As model is trained on the existing dataset, doesn't perform good on NIST dataset

### Iteration 2:
Model trained on - existing dataset + NIST misclassifications (after inference using old model)\
Model accuracy achieved -83.30%\
Reasoning - After training the model on NIST misclassifications, improvement in accuracy

### Iteration 3:
Model trained on - existing dataset + NIST misclassifications (after inference using previous checkpoint)\
Model accuracy achieved - 93.90%\
Reasoning - After training the model on NIST misclassifications as per previous checkpoint, improvement in accuracy

### Iteration 4:
Model trained on - existing dataset + manually collected dataset from sheets (~1K images)\
Model accuracy achieved - 94.10%\
Reasoning - Training the model upon previous checkpoint and adding manually collected data, improvement in accuracy

# Handwritten Digits model

### Iteration 1:
Model trained and inference on - Existing dataset\
Model accuracy achieved - 99.90%

Model inference on - NIST dataset (unseen data)\
Model accuracy achieved - 60.00%

Model inference on - obtained production data (~50 samples)\
Model accuracy achieved - 97.70%

**Average accuracy across all datasets - 85.8%**\
Reasoning - As model is trained on the existing dataset, doesn't perform good on NIST dataset

### Iteration 2:
Model trained on - Existing dataset + NIST misclasifications\
Model accuracy - 96.40%\
Reasoning - After training the model on NIST misclassifications, improvement in accuracy

### Iteration 3:
Model trained on - Existing dataset + NIST misclasifications + production dataset (~50 samples)\
Model accuracy - 99.70%\
Reasoning: After training the model on NIST misclassifications and production dataset, improvement in accuracy

### Iteration 4:
Model trained on - Existing dataset + NIST misclasifications + manually collected dataset from sheets (~8.6k samples)\
Model accuracy - 98.30%\
Reasoning: As averaging upon a large production dataset, the accuracy slightly dips as compared to iteration 3

# Sample dataset images

### Existing dataset

![0a7aeffd9b0945eba2efb3200c6dbdbf](https://user-images.githubusercontent.com/104554231/228728177-60cddbd7-22f0-44b6-bd05-f7bbeb6315f1.jpg)
![0a8c439f9b9d4642a5a9b6d2b5c11758](https://user-images.githubusercontent.com/104554231/228728184-5045a4a5-b0fe-4a4d-8b73-e53d37d4bbac.jpg)
![0b4305d990a84a5293353328b74d8475__blurred](https://user-images.githubusercontent.com/104554231/228728186-6930fefe-a1c8-4c28-970a-8464ee3d2015.jpg)
![0d01e78980bf4598a293a2152cc6f835](https://user-images.githubusercontent.com/104554231/228728189-a58fb7de-0bf3-49f7-a6f9-afd4e069d453.jpg)
![0d225ecf1a9349428f822ac3c3a0d0a1](https://user-images.githubusercontent.com/104554231/228728191-75a8e437-ec15-404b-840a-0f5bc97f48a8.jpg)

### NIST dataset 

![hsf_2_00007](https://user-images.githubusercontent.com/104554231/228728286-35ac809f-441e-4b56-b7fb-caa1cf4da9c6.png)
![hsf_2_00024](https://user-images.githubusercontent.com/104554231/228728289-2346d6a4-3237-4c7a-b244-daaca3af46ff.png)
![hsf_2_00039](https://user-images.githubusercontent.com/104554231/228728294-5aed3735-01cd-4aa7-9f3a-f3fd3f233928.png)
![hsf_2_00091](https://user-images.githubusercontent.com/104554231/228728295-d2758183-b250-4caa-92c3-558fd2cfd899.png)
![hsf_2_00092](https://user-images.githubusercontent.com/104554231/228728296-dc3993f1-1885-4584-a1aa-028a74a6cff0.png)

### Manually collected 

![401](https://user-images.githubusercontent.com/104554231/228728425-c1a036fb-1491-4a6e-a8bb-1fe72d196b9f.png)
![405](https://user-images.githubusercontent.com/104554231/228728428-581150f9-5c1f-4878-907c-ac15ca0de8b9.png)
![601](https://user-images.githubusercontent.com/104554231/228728431-1e0ef0a6-97fe-431a-aad3-97c9074e0e1d.png)
![603](https://user-images.githubusercontent.com/104554231/228728435-02f347f2-6121-4b07-9c71-1aeaa57d87dc.png)
![img031-025](https://user-images.githubusercontent.com/104554231/228728438-d539773f-d99b-4232-8572-7e2004ca8310.jpg)

### Some unhandled misclassifications

![23858](https://user-images.githubusercontent.com/104554231/228728701-e26bcd8d-f14b-4e94-bc4b-b69d7d90594b.png)
![26248](https://user-images.githubusercontent.com/104554231/228728704-bb95de7b-6c58-4c1b-87c1-f18482aef419.png)
![32136](https://user-images.githubusercontent.com/104554231/228728706-69d44871-198c-4e4c-a329-870003f4416d.png)
![32225](https://user-images.githubusercontent.com/104554231/228728708-2426f1c9-cbb2-485c-8eeb-e99ff171ce26.png)
![33026](https://user-images.githubusercontent.com/104554231/228728710-6d2143e8-d810-4a7e-a01b-7e5ceb18e4fc.png)\
Reasoning: Generally occurs if the digits are written in corners of the cell/ overwriting by user