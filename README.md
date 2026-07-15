# AUSEcoSort
#Project Overview 
In this Computer Vision Course our project focuses on sorting waste like plastics and aluminums. This concept shows a system made for the AUS campus, and it sort and manages recyclable waste by using image detection together with neural network tools.Rather than relying on people at all, it identifies plastic bottles and aluminum cans through digital vision methods.
The project will we use pretraining model to prepare the model on how to work and distinguish between the plastic and aluminium can, then will use transfer learning with MobileNetV2 and ResNet50, with an interactive Gradio that will allow the user to test the model on spot. 

**Instructions:**

**Step 1**
- Verify that the GPU is working well to avoid any unexpected crash or technical issues.
- When running the **first cell**, it will verify if the GPU is working well
- The **second** Cell will connect the google colab notebook with the AUS google drive, to be safe from any data loss if any connection loss happened.
- The **third cell** we will import all important libraries that will be used in the project, we learned how to use multiple new libraries so it can satisfy our need for the project  

**Step 2**

- For our project, we have used **Kaggle Garbage Classificarion dataset**, but only took into account the 2 classes we actually need which is **Plastic** (for plastic bottle) and **Metal** (for aluminium cans).
- Kaggle: https://www.kaggle.com/datasets/asdasdasasdas/garbage-classification . When entering the website, we created an account and then wen to the seetings to create a new API token to download the dataset into our computer. After that we will run cell where we iport the full, and choose the file we just downloaded from Kaggle.json
- The following cell will confirm if the dataset was downloaded successfully or not
- Finally we will rename the classes of the kaggle dataset into the names that we want to use for our project, as well as clarify how many images we have for each object.

**Step 3**

- To ensure that the model is trained with our targetted classes, we will need to "clean" and remove all unreliable images / files from the dataset. But in our specific dataset we have 0 items removed, which means all images/files are what we actually need.

**Step 4**
The dataset is now split into training -70%, Validation - 15%, and testing - 15%. The purpose of this is to train the model fairly by first studying all the possible images, then monitor the performance of the training, and finally test the training. This is a good approach to avoid the model memorizing any images which would then have an effect when giving other random pictures. so the next few cells is where we train the model with the imges of the dataset.

**Step 5**
We then used a training helper for the model for early stopping, so once the model is fully trained and no new training is being done, the model would stop early. The maximum training epoch was set for 15, but with the training helper it stopped after 8 epochs as the validation accuracy is no longer improving
We have then recived the outputs of the graphs and showed the difference between the Accuracy and loss of training and validation.

**Step 6**
After training the model, the performance of each model is evaluated using several metrics to measure the accuracy of classifying the plastic and aluminium images. We then get the output of different metric values like Accuracy, Precision, Recall, and F1-Score

**Step 7**
We then combined both MobileNetV2 and ResNet50 to imrove the performance, so instead of relying in only 1 model we have combined the two to get a better final predicitoon.

**Step 8**
As for the Ablation Studies, the purpose is to detemine which component actually improves the result of the training, instead of only reporting it with 1 model.

**Step 9**
Finally, summarizing up we compared all the experimental results both in a table and bar chat

**Step 10**
We finally save the models and perform a demo to test both models, and see if the model as working as it should. 
We have used an interactive interface using Gradio. When running the cell it will then ask for the user to input images and the model will verify wether the picture is classified as plastic bottle or aluminium can.
