End-to-End Artificial Neural Network (ANN) for Regression

A deep learning regression project built from scratch using PyTorch and Scikit-Learn, covering data preprocessing, neural network training, evaluation, and loss visualization.

Project Workflow

## 1. Data Preprocessing & Scaling
• Train-Test Split: Split data into training and testing/validation sets to prevent data leakage.
• Standardization (StandardScaler): Scaled features to a mean of 0 and standard deviation of 1 for stable gradient updates.
• Tensor Conversion & Batching: Converted scaled arrays/DataFrames into PyTorch FloatTensor objects and loaded them with TensorDataset and DataLoader for mini-batch processing.
## 2. Neural Network Architecture (nn.Module)
• Model Design: Built a sequential Multi-Layer Perceptron (MLP) using dense nn.Linear layers.
• Activation Functions: Used nn.ReLU on hidden layers for non-linearity and a linear output layer (no activation) to predict continuous values.
## 3. Training & Validation Loop
• Forward & Backward Propagation: Passed mini-batches through the model, calculated error with MSELoss, computed gradients via loss.backward(), and updated weights using the Adam optimizer (optimizer.step()).
• Validation: Checked validation loss every epoch using model.eval() and torch.no_grad(), saving the best checkpoint as best_model.pt.
## 4. Evaluation & Visualization
• Loss Curves: Plotted training vs. validation loss per epoch with Matplotlib to check for overfitting or underfitting.
• Metrics: Evaluated test predictions using MSE and R² Score, alongside actual-vs-predicted comparisons.

Tech Stack

• Deep Learning: PyTorch (torch.nn, torch.optim, DataLoader)
• Preprocessing & Metrics: Scikit-Learn (StandardScaler, train_test_split, mean_squared_error, r2_score)
• Data & Plotting: Pandas, NumPy, Matplotlib