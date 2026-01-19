# Quantum Machine Learning 

# Description 
This project explores **Quantum Machine Learning (QML) using Variational Quantum Circuits and Quantum Kernel methods under near-term quantum (NISQ) constraints**.

------

# Objective
 The primary objective is to design and implement a QML clasifier which outperforms classical ML model which when performed on a binary classification problem (financial frauds dataset) and limited by constraints on the number of qubits and circuit depth .

-----

# Overview
Quantum Machine Learning (QML) is an emerging research area that explores how quantum computers can be used to enhance or complement traditional machine learning techniques. While many theoretical studies suggest that QML could offer significant advantages over classical approaches, today’s quantum hardware still faces major limitations, such as a small number of qubits and high noise levels. Because of this, hands-on experimentation with real quantum devices is crucial to understanding what QML can realistically achieve in the near term.

In this project, a binary credit card fraud detection task is implemented using a synthetic dataset containing eight features .ince current quantum hardware supports only a limited number of qubits, we reduced the dataset to four key features. These features are fed into a quantum circuit and processed using a hybrid quantum–classical learning approaches .

To evaluate the effectiveness of quantum classifiers, 2 QML approaches are used. The first uses variational quantum circuits, where quantum circuits are trained using classical optimization methods. The second approach relies on quantum kernel-based classifiers, which use quantum circuits to measure similarity between data points.In addition, a Quantum Neural Network(QNN) is implemented as an extension to demonstrate a more general quantum learning architecture that closely parallels classical neural networks Finally, we compare the performance of these quantum models with classical machine learning classifiers trained on the same reduced feature set. This comparison helps identify where quantum machine learning shows promise, as well as where it currently falls short in real-world, hardware-limited settings.

------

## Methodology
The project is structured into the following stages:

1. Data analysis and exploratory data analysis (EDA)
2. Feature selection and preprocessing with dimensionality reduction (≤ 4 features)
3. Training classical baseline models
4. Designing and training a Variational Quantum Classifier
5. Implementing a Quantum Kernel-based classifier
6. Comparative analysis using standard evaluation metrics

As an optional extension, a Quantum Neural Network (QNN) is implemented to demonstrate a more general quantum learning architecture.

-------

## Tools and Frameworks
- Python
- Qiskit
- PennyLane
- Scikit-learn
- NumPy, Pandas, Matplotlib

-------
## License
This project is licensed under the MIT License.
