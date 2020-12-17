# HUMAN IN THE LOOP (HITL)
Human in the loop(HITL) is a way to speed up the labeling process and improve model quality.

When you have a lot of documents to label, and analyze a lot of testing files to improve model quality,  it's a long process.   HITL can help you here.

## How does HITL work?

### Scenario 1: Analyze a local file and then add it to training set

1. Train a model with 5 labeled documents
![image](https://user-images.githubusercontent.com/73208113/99232732-40c19580-282d-11eb-939b-e4c510f6d576.png)
![image](https://user-images.githubusercontent.com/73208113/99232893-7797ab80-282d-11eb-82bd-fd1621af865d.png)
2. Pick a up local file and analyze it,   if you find there are incorrect fields,  you could add the document to training set then adjust the labels if necessary.
![image](https://user-images.githubusercontent.com/73208113/99233378-1ae8c080-282e-11eb-8af7-d038fb253e38.png)
![image](https://user-images.githubusercontent.com/73208113/99233940-d9a4e080-282e-11eb-9cb4-aa9c8ac00f33.png)
3. Train a new model with new labeling data.
![image](https://user-images.githubusercontent.com/73208113/99235040-4d93b880-2830-11eb-8386-d4075d971671.png)
4. Repeat step 2 - 3 until the model is good enough.

### Scenario 2: Auto-label current document

1. Upload lots of documents into your Azure blob storage,  train a model with at least 5 labeled documents. 
2. Click auto-label, FoTT will automatically pick up other files in the blob storage and analyze them,  then return the analyze results as label files. (note: there will be cost associated with using Form Recognizer Analyze API, please be aware). 
![image](https://user-images.githubusercontent.com/73208113/99234163-25578a00-282f-11eb-915a-9222024c46c6.png) 
3. Users can revise the labels of those files if necessary,  notice the icons of the document are changed, indicating it’s been revised and ready to be used for training.
![image](https://user-images.githubusercontent.com/73208113/99234826-03123c00-2830-11eb-9262-94d72809f9c6.png)
4. You could start a new training session with newly revised files. 
5. Repeat step 2 - 4 until the model is good enough.
