## Project Overview

This project explores the use of computer vision and embedded AI to improve waste management through automated waste classification and sorting.

The system uses a convolutional neural network based on MobileNetV3Small, leveraging pretrained ImageNet weights through transfer learning to classify waste materials into three categories. The model was trained using TensorFlow, with image preprocessing and data pipeline optimisation techniques to improve classification consistency, training efficiency and generalisation.

To make the classifier suitable for deployment on resource-constrained hardware, the trained model was converted to TensorFlow Lite (TFLite) for execution on a Raspberry Pi 3 Model B.

The project demonstrates how lightweight deep learning models can bring computer vision capabilities to embedded systems, providing a foundation for real-time, autonomous waste-sorting applications.
