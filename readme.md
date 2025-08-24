**🖥️ svm & decision tree practice tasks**

this repository contains practice exercises for support vector machines (svm) and decision trees, covering both classification and regression problems. visualizations are included to make model behavior clearer. 📊

**📌 tasks overview**

**q1) linear separability (binary classification)**

dataset: svm_linear.csv (200 rows, 2 features)
task: train an svm with linear kernel to classify two classes.
deliverables:
model accuracy
decision boundary plot

**q2) effect of kernel (binary classification)**

dataset: svm_kernel.csv (200 rows, circular pattern)
task: train svm with linear kernel and svm with rbf kernel.
deliverables:

compare accuracy of linear vs rbf

plot decision boundaries for both kernels

**q3) multiclass classification with svm**

dataset: svm_multi.csv (3 classes, 2 features, 300 rows)
task: train svm with rbf kernel for 3-class classification.
deliverables:

confusion matrix

accuracy

q4) simple classification tree
dataset: dt_class.csv (200 rows, 2 features + label)
task: train a decision tree classifier.
deliverables:

visualize the tree

report test accuracy

**q5) effect of tree depth**

dataset: dt_depth.csv (200 rows, 2 features)
task: train decision trees with max_depth = 2, 5, none.
deliverables:

compare train and test accuracy for different depths

**q6) regression tree**

dataset: dt_reg.csv (200 rows, x → y with noise)
task: fit decision tree regressor to predict y.
deliverables:

compare rmse for depths 2, 5, none

**🛠️ tools & libraries**

python 🐍
scikit-learn (svm, decision trees, metrics)
matplotlib / mlxtend for visualization 📊
pandas / numpy for data handling

**⚡ how to run**
install required libraries:

pip install scikit-learn matplotlib pandas numpy mlxtend


run the jupyter notebook / python script for each task.
check outputs: accuracy, confusion matrix, rmse, and plots.

**🎯 key learning points**
svm: understanding linear vs non-linear kernels, binary vs multiclass.
decision tree: understanding tree depth, overfitting/underfitting, regression vs classification.
visualization helps in understanding model decisions clearly 👀.
