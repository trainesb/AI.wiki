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
dataset = tfds.load(name='wider_face:0.1.0', split='train', with_info=True)
print(info)
print(info.features)
```

          OR

```python
dataset_builder = tfds.builder("wider_face:0.1.0")
dataset_builder.download_and_prepare()
data = dataset_builder.as_dataset(split='train')
data
info = dataset_builder.info
print(info)
print(info.features)
```
visualize dataset
```
fig = tfds.show_examples(info, dataset)
```