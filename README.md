# \# AI and Machine Learning Coursework – Group 2026

# 

# \## 1. Project Overview

# 

# This repository contains the implementation and experimental work completed for the AI and Machine Learning group coursework.

# 

# The project focuses on image classification using the CIFAR-10 dataset and explores different neural network architectures and techniques using Python and PyTorch.

# 

# The main objectives of this coursework are to:

# 

# \- Implement and evaluate a Multi-Layer Perceptron (MLP).

# \- Develop a Convolutional Neural Network (CNN) for image classification.

# \- Investigate the effects of regularisation techniques on model performance and generalisation.

# \- Compare CNN architectures by varying network width and depth.

# \- Analyse model performance using appropriate evaluation metrics and visualisations.

# 

# \## 2. Dataset Description

# 

# The experiments use the CIFAR-10 image classification dataset.

# 

# CIFAR-10 contains 60,000 colour images of size 32 × 32 pixels, divided into 10 different classes.

# 

# The original dataset consists of:

# 

# \- 50,000 training images.

# \- 10,000 test images.

# 

# For the experiments, the training data is divided into training and validation subsets:

# 

# \- 45,000 training images.

# \- 5,000 validation images.

# 

# The test dataset is kept separate for final model evaluation.

# 

# The ten image classes are:

# 

# 1\. Airplane

# 2\. Automobile

# 3\. Bird

# 4\. Cat

# 5\. Deer

# 6\. Dog

# 7\. Frog

# 8\. Horse

# 9\. Ship

# 10\. Truck

# 

# \## 3. Coursework Exercises

# 

# \### Exercise 1 – Multi-Layer Perceptron (MLP)

# 

# This exercise implements a Multi-Layer Perceptron for CIFAR-10 image classification.

# 

# The model uses fully connected layers to learn image representations and classify images into the ten CIFAR-10 categories.

# 

# The experiment evaluates the model using training loss, validation performance and test accuracy.

# 

# 

# \### Exercise 2 – Convolutional Neural Network (CNN)

# 

# This exercise implements a Convolutional Neural Network for CIFAR-10 image classification.

# 

# The architecture uses convolutional layers, ReLU activation functions and max-pooling layers to extract spatial features from images.

# 

# The CNN performance is evaluated and compared with the MLP model from Exercise 1.

# 

# 

# \### Exercise 3 – Regularisation Techniques

# 

# This exercise investigates the effects of regularisation techniques on CNN performance and generalisation.

# 

# The experiments compare three models:

# 

# \- Baseline CNN

# \- Dropout CNN

# \- Data Augmentation CNN

# 

# The models are evaluated using training performance, test accuracy, test loss and generalisation gap.

# 

# 

# \### Exercise 4 – Model Comparison

# 

# This exercise investigates how CNN architecture changes influence model performance and complexity.

# 

# Two experimental investigations are conducted:

# 

# \*\*Width Comparison\*\*

# 

# CNN models with different numbers of convolutional filters are compared to investigate the effects of network width.

# 

# \*\*Depth Comparison\*\*

# 

# CNN models with different numbers of convolutional layers are compared to investigate the effects of network depth.

# 

# The experiments consider validation accuracy, training loss and the number of trainable parameters.

# 

# 

# \## 4. Technologies and Tools

# 

# The coursework uses the following technologies and tools:

# 

# \- \*\*Python\*\* – Main programming language.

# \- \*\*PyTorch\*\* – Neural network implementation and model training.

# \- \*\*Torchvision\*\* – CIFAR-10 dataset loading and image transformations.

# \- \*\*NumPy\*\* – Numerical operations.

# \- \*\*Matplotlib\*\* – Results visualisation and plotting.

# \- \*\*Jupyter Notebook\*\* – Development, experimentation and documentation.

# 

# \## 5. Repository Structure

# 

# ```text

# AI-ML-Coursework-Group-2026-Final/

# │

# ├── Exercise\_1\_MLP/

# │   └── Exercise\_1\_MLP.ipynb

# │

# ├── Exercise\_2\_CNN/

# │   └── Exercise\_2\_CNN.ipynb

# │

# ├── Exercise\_3\_Regularisation/

# │   └── Exercise\_3\_Regularisation.ipynb

# │

# ├── Exercise\_4\_Model\_Comparison/

# │   └── Exercise\_4\_Model\_Comparison.ipynb

# │

# └── README.md

# ```

# 

# \## 6. How to Run the Notebooks

# 

# Follow these steps to run the coursework notebooks:

# 

# 1\. Clone or download this repository.

# 2\. Install Python and the required Python packages.

# 3\. Install Jupyter Notebook or JupyterLab.

# 4\. Open the required `.ipynb` file.

# 5\. Execute the notebook cells in their intended order.

# 

# The notebooks contain the implementation, experiments and evaluation results for each exercise.

# 

# \## 7. Group Contributions

# 

# The coursework was completed collaboratively, with individual responsibility assigned to the following exercises:

# 

# | Group Member | Contribution |

# |---|---|

# | WAPA Wickramasinghe:10965654 | Exercise 1 – MLP |

# | Samarasinghe Wijethunga:10965662 | Exercise 2 – CNN |

# | KAYN Kuruppu:10965426| Exercise 3 – Regularisation and Exercise 4 – Model Comparison |

# 

# The group also collaborated on organising experimental results, analysing findings and preparing the coursework report.

# 

# \## 8. Project Purpose

# 

# This repository provides an organised record of the implementations and experiments carried out during the AI and Machine Learning coursework. It demonstrates the application of neural network architectures, model evaluation and comparative analysis for image classification using deep learning techniques.

