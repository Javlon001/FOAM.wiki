As we told in the introduction, we can fix variance and maximise Expected Return (in one way to construct portfolio with Mean Variance Model). However, fixing sigma return the output that is infeasible. One way to solve this issue is to relax the variance constraint with upper bound. After having relaxed, Maximum Expected Return is found: 

![Alt](https://raw.githubusercontent.com/Javlon001/FOAM/main/Analysis/Portfolio_Weights_for_ER_max.png)

In the same method, by replacing the Maximise with Minimise, the minimum Expected Return is also found: 

![Alt](https://raw.githubusercontent.com/Javlon001/FOAM/main/Analysis/Portfolio_Weights_for_ER_min.png)

Afterwards, the 5 evenly spaced expected returns in the range (ER_min, ER_max) are specified, with mu1 being ER_min and mu5 being ER_mx. Thereafter, by iteration the asset weights in constructed portfolio for each µ are found and plotted as follows:

<p align="center">
  <img src="https://raw.githubusercontent.com/Javlon001/FOAM/main/Analysis/mu2_weights.png" width="30%" />
  <img src="https://raw.githubusercontent.com/Javlon001/FOAM/main/Analysis/mu3_weights.png" width="30%" />
  <img src="https://raw.githubusercontent.com/Javlon001/FOAM/main/Analysis/mu4_weights.png" width="30%" />
</p>


