# CS5710 – Machine Learning  
## Home Assignment 1

---

## Student Information
- **Name:** Bala Aravind Nali  
- **Student ID:** 700791579  
- **Course:** CS5710 – Machine Learning  
- **Semester:** Spring 2026  
- **University:** University of Central Missouri  

---

## Assignment Overview
This assignment focuses on understanding **linear regression, loss functions, and optimization using Gradient Descent**.  
Both analytical reasoning (by-hand calculations) and programming-based implementation are used to build intuition about model fitting, error minimization, and convergence behavior.

The assignment consists of **seven tasks**, progressing from manual model evaluation to full Gradient Descent implementation and comparison with the closed-form solution.

---

## Task 1 — Function Approximation by Hand
**Dataset:**  
(x, y) = {(1,1), (2,2), (3,2), (4,5)}

Two linear models were evaluated:

- θ = (1, 0)
- θ = (0.5, 1)

For each model, predictions, residuals, squared residuals, and Mean Squared Error (MSE) were computed manually.

### Result:
- Model θ = (1, 0) achieved **lower MSE (0.5)** compared to θ = (0.5, 1) with MSE = 1.125.
- Therefore, θ = (1, 0) fits the dataset better.

This task builds intuition on how parameter choices affect prediction error.

---

## Task 2 — Random Guessing Practice
A quadratic cost function was evaluated at two randomly chosen parameter values.

### Observations:
- One random guess was closer to the minimum by chance.
- However, random guessing does not use gradient or direction information.

### Conclusion:
Random guessing is inefficient because it provides **no guarantee of improvement**, while Gradient Descent systematically moves toward lower error using gradient information.

---

## Task 3 — First Gradient Descent Iteration
**Dataset:** (1,3), (2,4), (3,6), (4,5)

Gradient Descent was initialized with:
- θ = (0, 0)
- Learning rate α = 0.01

Two iterations were manually computed:
- Predictions
- Residuals
- Gradients
- Parameter updates
- Cost values

### Result:
The cost decreased after each iteration, demonstrating that **Gradient Descent moves parameters in the direction of minimizing error**.

---

## Task 4 — Compare Random Guessing vs Gradient Descent
**Dataset:** (1,2), (2,2), (3,4), (4,6)

Two random parameter guesses were compared with the result of the first Gradient Descent update.

### Observation:
- A random guess happened to give a lower error in this case.
- However, this was **purely by chance**.

### Conclusion:
Gradient Descent is more reliable because it **consistently reduces the cost**, while random guessing has no systematic improvement mechanism.

---

## Task 5 — Recognizing Underfitting and Overfitting
A scenario with:
- High training error
- High test error

### Interpretation:
- This is an example of **underfitting**.

### Reason:
The model is too simple to capture the underlying data pattern.

### Fixes:
- Increase model complexity  
- Add more informative features  

---

## Task 6 — Comparing Models
Two models were evaluated:

- **Model A:** Fits training data well, performs poorly on unseen data  
- **Model B:** Performs poorly on both training and unseen data  

### Analysis:
- Model A → **Overfitting** (low bias, high variance)
- Model B → **Underfitting** (high bias, low variance)

### Recommendations:
- Reduce complexity or add regularization for Model A
- Increase complexity or features for Model B

This task emphasizes the **bias–variance tradeoff**.

---

## Task 7 — Programming: Gradient Descent for Linear Regression

### Dataset
Synthetic data generated using:
y = 3 + 4x + ε, where ε is Gaussian noise  
- 200 samples  
- x ∈ [0, 5]

---

### Closed-Form Solution (Normal Equation)
The analytical solution was computed using:
θ = (XᵀX)⁻¹Xᵀy

The estimated intercept and slope closely match the true underlying parameters.

---

### Gradient Descent Implementation
- Initial parameters: θ = (0, 0)
- Learning rate: η = 0.05
- Iterations: 1000
- Loss function: Mean Squared Error (MSE)
- Bias column of ones added to X

The loss decreases rapidly and stabilizes, indicating proper convergence.

---

### Comparison and Results
Both Gradient Descent and the closed-form solution produce nearly identical intercept and slope values.  
This confirms that Gradient Descent successfully converged to the optimal solution.

---

## Visualizations Included
- Raw data scatter plot
- Closed-form fitted regression line
- Gradient Descent fitted regression line
- Loss vs iterations curve

---

## Files in Repository
- `gradient_descent.py` / `gradient_descent.ipynb` — Full implementation
- `README.md` — Project documentation

---

## How to Run
```bash
python gradient_descent.py
