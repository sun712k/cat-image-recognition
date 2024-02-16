# Purrfect Identification: Image Classification for Recognizing My Cat and other Cats

<img src="https://github.com/sun712k/cat-recognition/blob/7bdd3fe48f2affdbbf1983127245fb5976eefde3/image/mellow%20face_recognized.jpg" alt="Image" width="60%">

### Project Overview
The goal of this project is to develop an image classification model capable of accurately distinguishing between images of cats and my own cat, Mellow. It utilizes a combination of images of diverse cat breeds sourced from online repositories and personal photos of Mellow. Given the limited availability of data, transfer learning techniques are employed to enhance model performance. The model achieved a training accuracy of 100% and a validation accuracy of 95%.

### Data Understanding
The "cats" class encompasses photos of Siamese cats sourced from online repositories, as well as images of other cat breeds obtained from the "Dogs vs. Cats" dataset available on [Kaggle](https://www.kaggle.com/c/dogs-vs-cats/data). On the other hand, the "my_cat" class comprises personal photos of my cat, Mellow, who is a Siamese cat with distinctive blue point markings. It is essential for the model to effectively differentiate between other Siamese cats and my cat. To address this, I collected additional photos of other Siamese cats and adjusted the dataset to ensure an equal representation of Siamese cats and other species within the "cats" class.

### Modeling and Evaluation 
Transfer learning techniques, specifically InceptionV3 and EfficientNetV2B0, are utilized in conjunction with experimentation on top layers, learning rates, and fine-tuning strategies to optimize model performance. Among these approaches, the transfer learning method leveraging EfficientNetV2B0 with optimal learning rate achieved the highest validation accuracy of 95%.

- Model 0: a CNN with 4 convolutional layers
- Model 1: a transfer learning model(inception-V3)
- Model 2: a transfer learning model(EfficientNetV2B0)
- Model 3: a transfer learning(EfficientNetV2B0) with different top layers
- Model 4: a transfer learning(EfficientNetV2B0) with optimal learning rate
- Model 5: a transfer learning(EfficientNetV2B0) with fine-tuning

<img src="https://github.com/sun712k/cat-recognition/blob/98050771781a8ef6a79be08b9611f54b6c3075fe/image/Model%20Comparison.png" alt="Image" width="60%">

### Conclusion
The model demonstrates robust performance with 100% accuracy on the test data. When the predicted probability threshold is set at 0.5, there is a slight decrease in accuracy when distinguishing between my cat and other Siamese cats. However, raising the threshold to over 0.70 significantly improves the model's performance, showcasing proficiency in classifying my cat from different species, including Siamese cats with the same color point. Despite the constraints of the very small dataset, the model performs admirably overall. It holds potential for various useful applications, such as an automatic feeder for multi-cat homes or a door that automatically opens by recognizing the owner's outdoor cat.

![image](https://github.com/sun712k/cat-recognition/assets/120434553/6845e433-ed25-430e-92bb-d91ce60f6941)

