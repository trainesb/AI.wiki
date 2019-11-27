How to train a neural network to classify images using TensorFlow Keras
```python
from __future__ import absolute_import, division, print_function, unicode_literals

# TensorFlow and tf.keras
import tensorflow as tf
from tensorflow import keras

# Helper libraries
import numpy as np
import matplotlib.pyplot as plt

print(tf.__version__)
```

## Import Dataset
For this example I will be using _open_images_v4_ which contains ~9M images which are annotated with image-level labels and object bounding box.