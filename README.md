# cifar100-cnn-classifier

CIFAR-100 CNN (PyTorch)
What this project does

A Convolutional Neural Network (CNN) built using PyTorch to classify images from the CIFAR-100 dataset (100 classes).

Model
4 Conv layers (3→32→64→128→256)
Batch Normalization
ReLU activation
Max Pooling
Fully Connected Layer
Dropout
Training
Optimizer: Adam
Loss: CrossEntropyLoss
Batch size: 32
Epochs: 120
Results
Train Accuracy: ~69%
Test Accuracy: ~56%
What I learned
How CNN layers extract features
Effect of pooling on image size
Overfitting vs generalization
Optimizer impact (SGD vs Adam)
Next steps
Improve accuracy
Try deeper models (ResNet)
Tune hyperparameters
Author

Aman Shaikh
