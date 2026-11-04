# Program 5: Handwritten Digit Recognition Using RNN (LSTM)

**Aim:** To implement an LSTM-based Recurrent Neural Network to
recognize handwritten digits (0--9).

**Dataset Used:** MNIST dataset, containing 60,000 training images and
10,000 testing images. Each image is a 28 × 28 grayscale image.

**Results:** The images are processed as sequences of 28 rows, each
containing 28 pixel values. An LSTM model with 128 units and a 10-class
softmax output is trained for 10 epochs. The model is evaluated using
test accuracy; the actual accuracy is shown in the notebook output.

**Output Screenshots:** Add screenshots of the model training, accuracy,
and sample predictions here, if required.

**Folder Structure:**

``` text
Lab5_RNN/
├── Lab5_RNN_MNIST_Student.ipynb
├── README.md
└── screenshots/
    └── output.png
```
