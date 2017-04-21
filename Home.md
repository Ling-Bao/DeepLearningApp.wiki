Welcome to the DeepLearningApp wiki!

# 应用一 MNIST分类
## 1 Tensorflow版本
* 0.11

---
## 2 功能
* 用于tensorflow学习和深度学习入门

---
## 3 模型训练
* cd DeepLearningApp/MnistClassify/
* python first_cnn.py

---
## 4 tensorboard可视化训练和测试log
* tensorboard --logdir=./log/train
* tensorboard --logdir=./log/test

---
## 5 模型结构
![模型结构](https://github.com/Ling-Bao/DeepLearningApp/blob/master/MnistClassify/nn.jpg)

---

---

# 应用二 PixelCNN
## 1 环境配置
* Tensorflow 1.0
* Python 2.7
* Ubuntu 16.04

---
## 2 功能
* dnn_tools.py用于测试TFRecord以及Network框架
* PixelCnn.py用于生成与输入图像相同的图像

---
## 3 模型训练
* TFRecord测试与Network训练/推理
* cd DeepLearningApp/PixelCnn/
* python dnn_tools.py
* python PixelCnn.py

---
## 4 tensorboard可视化PixelCNN训练log
* tensorboard --logdir=./train