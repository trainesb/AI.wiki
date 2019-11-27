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
For this example I will be using [_wider_face_](https://www.tensorflow.org/datasets/catalog/wider_face)
```python
# Construct a tf.data.Dataset
dataset = tfds.load(name='wider_face', split='train', shuffle_files=True)

# Build input pipeline
dataset = dataset.shuffle(1000).batch(128).prefetch(10)
for features in dataset.take(1):
  images = features['image']
  label = features['label']
  print(features)
  print('\n')
```