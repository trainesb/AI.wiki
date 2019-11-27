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
For this example I will be using [_voc_](https://www.tensorflow.org/datasets/catalog/voc)
```python
dataset, info = tfds.load(name='voc', split='train', data_dir='data', with_info=True)
print(info)
print(info.features)
test_data = info.splits['test']
print(test_data)
train_data = info.splits['train']
print(train_data)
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