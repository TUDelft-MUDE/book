# Review and Quiz

## Multiple choice questions

::::{question}
:type: multiple-choice
:variant: multiple-select
:admonition:
:class: exercise
:columns: 1
:nocaption:

```{figure} https://github.com/TUDelft-MUDE/source-files/raw/main/file/ml_quiz.png
:width: 600px
```

Look at the two models above. Both are trained with $N = 10$ data points but with models with
different levels of complexity. From the options below, mark all that apply:

---
[ ] The model on the left has high bias and very low variance
> It is the opposite, the model on the left has very high variance
[x] The model on the right is much less sensitive to specific realizations of a $N = 10$ dataset than the model on the left
[x] The model on the left is more sensitive to noise than the one on the right
[ ] Comparing the training loss of both models, the one on the right would have a much lower value.
> Models with high bias tend to have higher training loss
---

::::

::::{question}
:type: multiple-choice
:variant: multiple-select
:admonition:
:class: exercise
:columns: 1
:nocaption:

```{figure} https://github.com/TUDelft-MUDE/source-files/raw/main/file/ml_quiz_2.png
:width: 600px
```

Look at the two models above. Both are trained with $N = 10$ data points but with models with
different levels of complexity. From the options below, mark all that apply:

---
[ ] The model on the left has high bias and very low variance
> It is the opposite, the model on the left has very high variance
[x] The model on the right is much less sensitive to specific realizations of a $N = 10$ dataset than the model on the left
[x] The model on the left is more sensitive to noise than the one on the right
[ ] Comparing the training loss of both models, the one on the right would have a much lower value.
> Models with high bias tend to have higher training loss
---

::::

::::{question}
:type: multiple-choice
:variant: multiple-select
:admonition:
:class: exercise
:columns: 1
:nocaption:

```{figure} https://github.com/TUDelft-MUDE/source-files/raw/main/file/ml_quiz_3.png
:width: 300px
```

The neural network above (left plot, orange line) is trained on a small dataset with $N = 10$ training points. Assume you have access to the ground truth (left plot, black) and an accurate estimation of the expected prediction error (right plot, black). The training loss computed on the $N = 10$ dataset is also plotted (right plot, blue). This model highly overfits the training data. From the following options, mark the ones that represent valid approaches to alleviate this overfitting:

---
[ ] Include an $L_2$ regularization term to the network with $\lambda = 0$
> Using $\lambda = 0$ would mean regularization is disabled and would not do anything for you
[x] Keep model complexity unchanged but gather more data
[ ] Stop training as soon as the training loss stabilizes
> This is no use, overfitting has already happened long before that
[x] Reduce the number of hidden layers of the neural network
---

::::

::::{question}
:type: multiple-choice
:variant: single-select
:admonition:
:class: exercise
:columns: 1
:nocaption:

```{figure} https://github.com/TUDelft-MUDE/source-files/raw/main/file/ml_quiz_3.png
```

To train a regression model, you decide to split the original dataset into training, validation and test portions. You then use Stochastic Gradient Descent (SGD) to train the model for a number of epochs. Logging the values of the loss function computed with these different sets, you plot their evolution with the number of training epochs and get the result you can see above. At which point would you stop training the model?

---
[x] At Point A, when the validation loss is at a minimum, but still at a relatively high value
> Using $\lambda = 0$ would mean regularization is disabled and would not do anything for you
[ ] At Point B, when the test loss is at a minimum and achieves a lower value than the validation loss ever does
> We should only look at the test set at the very end of model building to get an unbiased error measure
[ ] At Point C, when the training loss stabilizes at a very low value
> At this point overfitting already took place
[ ] At Point D, the end of training
> At this point overfitting already took place
---

::::

::::{question}
:type: multiple-choice
:variant: multiple-select
:admonition:
:class: exercise
:columns: 1
:nocaption:

Mark all the options that are true about the different types of machine learning models for regression:

---
[x] A linear model with nonlinear basis functions $y(x,\mathbf{w}) = \sum_{j=0}^M w_j \phi_j(x) = \mathbf{w}^T \boldsymbol{\phi} (x)$ is a parametric model because of the parameters $\mathbf{w}$
[ ] A neural network consists of parameters and depends on hyperparameters. For this reason, it is called a hyperparametric model
> There is no such thing as a hyperparametric model. Neural networks are parametric because of the weights $\mathbf{w}$
[ ] In $k$-nearest neighbors, $k$ determines the number of neighbors considered. This means $k$-nearest neighbors is a parametric model, with $k$ the parameter.
> $k$ is linked to model complexity, so we consider it a hyperparameter. Other than $k$, we have no other parameters and need to look at the dataset every time predictions are made, so kNN is non-parametric
[ ] For a linear model in the form $y(x,\mathbf{w}) = w_0 + w_1 x_1$, we fix the slope $w_1 = 0$, creating the model $y(\mathbf{w}) = w_0$. Because this model is independent of $x$, it is no longer a parametric model
> $w_0$ is still a parameter!
---

::::

::::{question}
:type: multiple-choice
:variant: multiple-select
:admonition:
:class: exercise
:columns: 1
:nocaption:

Consider a neural network with weights $\mathbf{w}$, ReLU activation and early stopping (the model training is stopped after the validation error has not decreased for a number of epochs). The dataset is split into a training, validation and test set. Mark all the options that are true:

---
[x] The choice for a ReLU activation function influences the network architecture. It is therefore a hyperparameter.
[x] Imagine the test set is replaced by new points. Training a new model with the same hyperparameters and random seed initialization will result in the exact same $\mathbf{w}$
[ ] Imagine the validation set is replaced by new points. Training a new model with the same hyperparameters and random seed initialization will result in the exact same $\mathbf{w}$
> With early stopping, the validation set indirectly affects the weights
[ ] Imagine the training set is replaced by new points. Training a new model with the same hyperparameters and \emph{random seed initialization} will result in the exact same $\mathbf{w}$.
> This one is fairly obvious, the gradient of the error over the training set is what makes $\mathbf{w}$ change
[ ] When you perform a hyperparameter study, you should choose the hyperparameters that lead to the lowest test error
> We should not touch the test dataset until the very end of model building
---

::::

## Exam example question

In the exam you will also be tested on open questions. Here is an example question:

`````{tab-set}
````{tab-item} Open question 1: 
What are the reducible and the irreducible loss?

Example answer:
```{toggle} Answer:
The irreducible loss represents the variance that will always be present in our model because we make noisy observations. Even if we had the perfect model, we would still have an expected loss greater than zero due to the noise inherent in our data.
The reducible loss is the difference between our current model and the perfect model.
```
````
`````

% START-CREDIT
% source: machine_learning
```{attributiongrey} Attribution
:class: attribution
This chapter is written by Iuri Rocha, Anne Poot, Joep Storm and Leon Riccius. {ref}`Find out more here <machine_learning_credit>`.
```
% END-CREDIT