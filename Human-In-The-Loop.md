(draft)

# HUMAN IN THE LOOP (HITL)
Human in the loop(HITL) is a way to speed up the labeling process and improve model quality.

When you have a lot of documents to label, and analyze a lot of testing files to improve model quality,  it's a long process.   HITL can help you here.

## how does HITL work?

### scenario 1: Analyze a local file and then add it to training set

1. train a model with 5 labeled documents
![image](https://user-images.githubusercontent.com/73208113/99215755-dd286f80-280e-11eb-8229-79bdedc6bc5e.png)
![image](https://user-images.githubusercontent.com/73208113/99215897-3db7ac80-280f-11eb-8222-4f0702a0736f.png)
2. pick a up local file and analyze it,   if you find there are incorrect fields,  you could add the document to training set then adjust the labels if necessary.
![image](https://user-images.githubusercontent.com/73208113/99216140-d9e1b380-280f-11eb-8cbd-289a65351e92.png)
![image](https://user-images.githubusercontent.com/73208113/99216273-3e047780-2810-11eb-9a5d-30b01c1643e1.png)
3. training new model with new labeling data.
![image](https://user-images.githubusercontent.com/73208113/99216381-7c019b80-2810-11eb-9b33-aea1429db3f4.png)
4. repeat step 2 - 3 until the model is good enough.

### scenario 2: Auto-label current document

1. upload lots of training documents into your Azure blob storage,  train a model with 5 labeled documents. 
2. click auto-label, FoTT will automatically pick up other files in the blob storage and analyze them,  then turn the analyze results as labels. 
![image](https://user-images.githubusercontent.com/73208113/99216494-c4b95480-2810-11eb-8c75-1d36eb09b3f7.png)
3. you can revise the labels of those files if necessary,  notice the icons of the document is changed, indicating it’s been revised and ready to be used for training.
![image](https://user-images.githubusercontent.com/73208113/99216659-237ece00-2811-11eb-84db-3d5fe7c2da1d.png)
4. you could start a new training session with newly revised files. 
5. repeat step 2 - 4 until the model is good enough.
