How to train a neural network to classify images using TensorFlow Keras
```python
from __future__ import absolute_import, division, print_function, unicode_literals

# TensorFlow and tf.keras
import tensorflow as tf
from tensorflow import keras

# Datasets
import tensorflow_datasets as tfds

# Helper libraries
import numpy as np
import matplotlib.pyplot as plt

print(tf.__version__)
```

## Import Dataset
For this example I will be using [_voc_](https://www.tensorflow.org/datasets/catalog/voc).
Download the dataset into data/ dir, then load both the train and test data
```python
train_data, train_info = tfds.load(name='voc', split='train', data_dir='data', with_info=True)
test_data, test_info = tfds.load(name='voc', split='test', data_dir='data', with_info=True)

print(train_info)
print(test_info)
```
visualize dataset
```
fig = tfds.show_examples(info, dataset)
```
| Label | Class     |
| ----- |:---------:|
| 0     | aeroplane |
| 1     | bicycle   |
| 2     | bird      |
...

class names aren't included in the data set so store them for later
```
class_names = ['aeroplane', 'bicycle', 'bird', 'boat', 'bottle', 'bus', 'car', 'cat', 'chair', 'cow', 'diningtable', 'dog', 'horse', 'motorbike', 'person', 'pottedplant', 'sheep', 'sofa', 'train', 'tvmonitor']
```
## Explore the Data
```
print(train_info.features['image'].shape)
```
## Preprocess the Data
```
for tr in train_data.take(1):
  img = tr["image"]
  plt.figure()
  plt.imshow(img)
  plt.colorbar()
  plt.grid(False)
  plt.show()
```
Pixel value falls between 0 and 255, scale it so it falls between 0 and 1.
```
for train in train_data.take(1):
  train_image = train["image"]
  train_image = tf.image.convert_image_dtype(train_image, tf.float32)
  print(train_image)
```