(draft)

# HUMAN IN THE LOOP (HITL)
Human in the loop(HITL) is a way to speed up the labeling process and improve model quality.

When you have a lot of documents to label, and analyze a lot of testing files to improve model quality,  it's a long process.   HITL can help you here.

## how does HITL work?

### scenario 1: Analyze a local file and then add it to training set

1. train a model with 5 labeled documents
![image](https://user-images.githubusercontent.com/73208113/99207612-5e750780-27f9-11eb-8e6b-983db906079e.png)
![image](https://user-images.githubusercontent.com/73208113/99207638-73519b00-27f9-11eb-977e-e2c0806f7970.png)
2. pick a up local file and analyze it,   if you find there are incorrect fields,  you could add the document to training set then adjust the labels if necessary.
![image](https://user-images.githubusercontent.com/73208113/99207675-8c5a4c00-27f9-11eb-9fbd-9bef2042fbd2.png)
![image](https://user-images.githubusercontent.com/73208113/99207862-0be81b00-27fa-11eb-9e96-f8a1c38db482.png)
3. training new model with new labeling data.
![image](https://user-images.githubusercontent.com/73208113/99207713-a431d000-27f9-11eb-80d4-919d1ec263e1.png)
4. repeat step 2 - 3 until the model is good enough.

### scenario 2: Auto-label current document

1. upload lots of training documents into your Azure blob storage,  train a model with 5 labeled documents. 
2. click auto-label, FoTT will automatically pick up other files in the blob storage and analyze them,  then turn the analyze results as labels. 
![image](https://user-images.githubusercontent.com/73208113/99207750-bc095400-27f9-11eb-8178-52527106a578.png)
3. you can revise the labels of those files if necessary,  notice the icons of the document is changed, indicating it’s been revised and ready to be used for training.
![image](https://user-images.githubusercontent.com/73208113/99207794-d6dbc880-27f9-11eb-98e2-a886c1e0865d.png)
4. you could start a new training session with newly revised files. 
5. repeat step 2 - 4 until the model is good enough.
