### Exercise 1.1

Markowitz Optimization Model (a.k.a **Mean-Variance Model**) has two built-in models: **MwV** and **MwER**.  
In Exercise 1.1, we are asked to construct the model for **MwV**, where the portfolio variance is minimized while fixing the expected return.

The mathematical formulation is as follows:

$$
\min_X \sum_{j=1}^{n} \sigma_j^2 X_j^2 + 2 \sum_{i=1}^n \sum_{j>i} \sigma_{ij} X_i X_j
$$

Subject to:  

$$
\sum_{j=1}^{n} X_j = 1 \tag{1.1.2}
$$

$$
\sum_{j=1}^{n} E(R_j) X_j = \mu \tag{1.1.3}
$$

$$
X_j \geq 0, \quad j = 1, 2, \ldots, n
$$

**Where:**
- Equation **(1.1.2)** is the **Portfolio Constraint**.
- Equation **(1.1.3)** ensures the **expected return** $E(R)$ equals the fixed value $\mu$.
- The final constraint $X_j≥0$ ensures **short-selling is not allowed** (non-negativity constraint).

---

### Exercise 1.2

In this exercise, we include the **cardinality constraint**, which imposes an upper bound on how many assets we want to include in our portfolio.

The updated formulation becomes:

$$
\min_X \sum_{j=1}^{n} \sigma_j^2 X_j^2 + 2 \sum_{i=1}^n \sum_{j>i} \sigma_{ij} X_i X_j
$$

Subject to:

$$
\sum_{j=1}^{n} X_j = 1
$$

$$
\sum_{j=1}^{n} E(R_j) X_j = \mu
$$

$$
X_j \geq 0, \quad j = 1, 2, \ldots, n
$$

Additional Constraints: 

$$
X_j \leq Y_j, \quad j = 1, 2, \ldots, n
$$

$$
\sum_{j=1}^{n} Y_j \leq k
$$

$$
Y_j \in \{0, 1\}, \quad j = 1, 2, \ldots, n
$$

**Explanation:**
- $Y_j$ is a **binary decision variable** to ensure that asset $j$ is either included or excluded.
- $\sum_{j=1}^{n} Y_j \leq k$: The sum of all $Y_j$'s must be less than or equal to the desired number of assets $k$.

---

### Exercise 2

As we told in the introduction, we can fix variance and maximise Expected Return (in one way to construct portfolio with Mean Variance Model). However, fixing sigma return the output that is infeasible. One way to solve this issue is to relax the variance constraint with upper bound. After having relaxed, Maximum Expected Return is found: 

![Alt](https://raw.githubusercontent.com/Javlon001/FOAM/main/Analysis/Portfolio_Weights_for_ER_max.png)

In the same method, by replacing the Maximise with Minimise, the minimum Expected Return is also found: 

![Alt](https://raw.githubusercontent.com/Javlon001/FOAM/main/Analysis/Portfolio_Weights_for_ER_min.png)

### Exercise 2.2
Afterwards, the 5 evenly spaced expected returns in the range (ER_min, ER_max) are specified, with mu1 being ER_min and mu5 being ER_mx. Thereafter, by iteration the asset weights in constructed portfolio for each µ are found and plotted as follows:

<p align="center">
  <img src="https://raw.githubusercontent.com/Javlon001/FOAM/main/Analysis/P_mu2_weights.png" width="33%" />
  <img src="https://raw.githubusercontent.com/Javlon001/FOAM/main/Analysis/P_mu3_weights.png" width="33%" />
  <img src="https://raw.githubusercontent.com/Javlon001/FOAM/main/Analysis/P_mu4_weights.png" width="33%" />
</p>

### Exercise 2.3
In the previous exercise we did not impose upper bound to how many assets we want in our portfolio. In this exercise, we want only two assets in our portfolios for each value of µ. That is, we are introducing cardinality constraint. 

<p align="center">
  <img src="https://raw.githubusercontent.com/Javlon001/FOAM/main/Analysis/P_mu2_weights with k=2.png" width="33%" />
  <img src="https://raw.githubusercontent.com/Javlon001/FOAM/main/Analysis/P_mu3_weights with k=2.png" width="33%" />
  <img src="https://raw.githubusercontent.com/Javlon001/FOAM/main/Analysis/P_mu4_weights with k=2.png" width="33%" />
</p>

