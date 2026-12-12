# Numerical Resolution of the Black–Scholes Equation 

Created as part of the PDE course at **CentraleSupélec**, this project provides a comparative study of numerical methods for pricing financial options (European and Barrier options).

<img width="2400" height="1600" alt="Figure 1" src="https://github.com/user-attachments/assets/da6df1ae-dda0-48e3-915e-7f14dd1378af" />


## Features
- **Finite Difference Methods**: Explicit and implicit implementations to solve the Black-Scholes PDE.
- **Supported Options**: 
  - European options (Call & Put).
  - Barrier options (Down-and-Out Call).
- **Benchmark Models**: Comparison of results against:
  - The closed-form Black-Scholes formula.
  - The binomial tree method.
  - Monte Carlo simulations.
- **Visualization**: 3D plots of option price as a function of time and underlying asset price.

## Installation
Clone the repository and install the dependencies:
```bash
pip install -r requirements.txt
