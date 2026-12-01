## Project Overview

This project focuses on developing an automated waste classification and sorting system that combines computer vision, embedded AI and robotic manipulation to improve waste segregation.

The system uses a deep learning model based on MobileNetV3Small to classify waste materials into three categories: paper, plastic and metal. Using transfer learning with pretrained ImageNet weights, the model achieved a classification accuracy of **91.05%**.

To enable deployment on resource-constrained hardware, the trained model was converted to TensorFlow Lite (TFLite) and deployed on a Raspberry Pi 3 Model B. The Raspberry Pi processes images, identifies the waste category and communicates the classification result to the robotic arm system.

Based on the predicted category, the robotic arm picks up the waste material and places it into the corresponding labelled collection box: paper, plastic or metal.

The project demonstrates the integration of lightweight deep learning, edge computing and robotic manipulation in an automated waste-management application.
