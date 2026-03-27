#  Plant Seedlings Classification with CNN

##  Overview

In this project we aim to classify different species of plant seedling images using deep learning techniques. We will do that with different models and compare their performances. The project has been inspired by one of the lessons in the Deep Learning Fundamentals lab held at WorldQuant University.

---

##  Dataset

The dataset consists of pictures of 12 different classes of plant seedlings. The dataset has been provided by a Kaggle competition.

---

##  Data Preprocessing

The images are resized to 224x224 pixels. In the final part of the notebook, we also use some data augmentation techniques such as random resized crops and horizontal flipping.

---

##  Models

We build two models: the first one is a customized convolutional neural network (CNN).  
The second is a transfer learning approach, modifying the last layer of ResNet18.  
We apply this second model both on the original dataset and after performing data augmentation to try to improve performance.

---

##  Results

The results show that both models perform well, and in particular transfer learning significantly reaches a high accuracy score.



