# Machine Learning Algorithms

This wiki contains detailed instructions, examples of usage, and additional resources for the machine learning algorithms implemented in this repository.

## Table of Contents
1. [Supervised Learning](#supervised-learning)
   - [Linear Regression](#linear-regression)
   - [Decision Tree](#decision-tree)
2. [Unsupervised Learning](#unsupervised-learning)
   - [K-Means Clustering](#k-means-clustering)
   - [Principal Component Analysis (PCA)](#principal-component-analysis-pca)
3. [Reinforcement Learning](#reinforcement-learning)
   - [Q-Learning](#q-learning)
   - [Deep Q-Network (DQN)](#deep-q-network-dqn)
4. [Deep Learning](#deep-learning)
   - [Simple Neural Network](#simple-neural-network)
   - [Convolutional Neural Network (CNN)](#convolutional-neural-network-cnn)
5. [Getting Started](#getting-started)
6. [Contributing](#contributing)
7. [Further Resources](#further-resources)
8. [Contact](#contact)

## Supervised Learning

### Linear Regression

The Linear Regression example demonstrates how to:
- Split data into training and testing sets.
- Train a linear regression model.
- Make predictions and evaluate the model's performance.

To run the example:
1. Navigate to the `SupervisedLearning` directory:
    ```bash
    cd SupervisedLearning
    ```
2. Run the `LinearRegression.py` script:
    ```bash
    python LinearRegression.py
    ```
3. The script will display the Mean Squared Error (MSE) and the predictions made by the model.

### Decision Tree

The Decision Tree example shows how to:
- Split data into training and testing sets.
- Train a decision tree model.
- Make predictions and evaluate the model's performance.

To run the example:
1. Navigate to the `SupervisedLearning` directory:
    ```bash
    cd SupervisedLearning
    ```
2. Run the `DecisionTree.py` script:
    ```bash
    python DecisionTree.py
    ```
3. The script will display the accuracy of the Decision Tree model and the predictions made.

## Unsupervised Learning

### K-Means Clustering

The K-Means Clustering example shows how to:
- Create sample data points.
- Apply the K-Means clustering algorithm.
- Plot the resulting clusters.

To run the example:
1. Navigate to the `UnsupervisedLearning` directory:
    ```bash
    cd UnsupervisedLearning
    ```
2. Run the `KMeansClustering.py` script:
    ```bash
    python KMeansClustering.py
    ```
3. The script will show a scatter plot with the clustered data points and centroids.

### Principal Component Analysis (PCA)

The PCA example demonstrates how to:
- Create sample data points.
- Apply PCA to reduce dimensionality.
- Plot the principal components.

To run the example:
1. Navigate to the `UnsupervisedLearning` directory:
    ```bash
    cd UnsupervisedLearning
    ```
2. Run the `PCA.py` script:
    ```bash
    python PCA.py
    ```
3. The script will show a scatter plot of the principal components.

## Reinforcement Learning

### Q-Learning

The Q-Learning example demonstrates how to:
- Initialize the gym environment.
- Train the agent using the Q-Learning algorithm.
- Evaluate the trained agent's performance.

To run the example:
1. Navigate to the `ReinforcementLearning` directory:
    ```bash
    cd ReinforcementLearning
    ```
2. Run the `QLearning.py` script:
    ```bash
    python QLearning.py
    ```
3. The script will display the agent's performance after training.

### Deep Q-Network (DQN)

The DQN example demonstrates how to:
- Initialize the gym environment.
- Train the agent using the DQN algorithm.
- Evaluate the trained agent's performance.

To run the example:
1. Navigate to the `ReinforcementLearning` directory:
    ```bash
    cd ReinforcementLearning
    ```
2. Run the `DQN.py` script:
    ```bash
    python DQN.py
    ```
3. The script will display the training progress and the agent's performance.

## Deep Learning

### Simple Neural Network

The Simple Neural Network example shows how to:
- Load and preprocess the MNIST dataset.
- Build and train a neural network.
- Evaluate the model's performance.

To run the example:
1. Navigate to the `DeepLearning` directory:
    ```bash
    cd DeepLearning
    ```
2. Run the `Neural_Network.py` script:
    ```bash
    python Neural_Network.py
    ```
3. The script will display the training accuracy and test accuracy of the neural network.

### Convolutional Neural Network (CNN)

The CNN example demonstrates how to:
- Load and preprocess the MNIST dataset.
- Build and train a convolutional neural network.
- Evaluate the model's performance.

To run the example:
1. Navigate to the `DeepLearning` directory:
    ```bash
    cd DeepLearning
    ```
2. Run the `CNN.py` script:
    ```bash
    python CNN.py
    ```
3. The script will display the training accuracy and test accuracy of the convolutional neural network.

## Getting Started

### Prerequisites

Ensure you have Python installed on your machine. You can download it from [python.org](https://www.python.org/).

### Installing Dependencies

To install the necessary libraries, you can use the provided `requirements.txt` file. Run the following command in your terminal:

```bash
pip install -r requirements.txt
```

### Contributing

Feel free to fork this repository and submit pull requests. For major changes, please open an issue first to discuss what you would like to change. Contributions are welcome to add new algorithms, improve existing ones, or enhance documentation.

### Further Resources

To learn more about the algorithms implemented in this repository, check out the following resources:
- [scikit-learn documentation](https://scikit-learn.org/stable/user_guide.html)
- [TensorFlow documentation](https://www.tensorflow.org/api_docs)
- [Gymnasium documentation](https://gymnasium.farama.org/)

### Contact

For any questions or issues, feel free to open an issue in this repository or contact me directly via [X](https://x.com/tomlikestocode).

