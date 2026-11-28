# Traffic Sign Recognition

This project trains a convolutional neural network to classify German traffic sign images from the GTSRB dataset.

## Requirements

- Python 3
- OpenCV
- NumPy
- scikit-learn
- TensorFlow

Install the dependencies:

```powershell
pip install -r requirements.txt
```

## Dataset

Place the GTSRB data in a directory such as:

```text
gtsrb/
  0/
  1/
  ...
  42/
```

Each subdirectory name must match a traffic sign category number from `0` to `42`.

## Train the model

Run the script from the project directory:

```powershell
python traffic.py gtsrb
```

To save the trained model, provide an output filename:

```powershell
python traffic.py gtsrb model.h5
```

The program loads the images, resizes them to `30 x 30` pixels, splits the data into a 60/40 train/test split, trains the network for 10 epochs, evaluates test accuracy, and optionally saves the model.
