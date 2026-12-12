# Calculation notebook

Hours: 1, 1.5, 2, 2.5, 3, 3.5, 4, 5. Marks: 42, 48, 55, 62, 68, 74, 81, 88.

## Manual checks
- n = 8; sum = 22.5; mean = 22.5/8 = 2.8125.
- Median = (2.5 + 3)/2 = 2.75.
- Sum of squared hours = 75.75. Sum of squared deviations = 75.75 - 8(2.8125²) = 12.46875.
- Population variance = 12.46875/8 = 1.55859375; sample variance = 12.46875/7 = 1.78125.
- Population SD = sqrt(1.55859375) = 1.248437; sample SD = sqrt(1.78125) = 1.334635 (rounded).
- Dot product = 2×4 + 3×5 = 23.
- Marks mean = 518/8 = 64.75. Population covariance = sum((hours - 2.8125)(marks - 64.75))/8 = 149.125/8 = 18.640625. Pearson r = covariance / (population SD of hours × population SD of marks) = 0.994997 (rounded).
- Outlier: replace 5 by 25; new sum = 42.5, mean = 5.3125; median remains 2.75. New sum of squares = 675.75; population variance = 675.75/8 - 5.3125² = 56.24609375. This is a deliberate invalid daily measurement.
- Constant vector: all entries equal 5, so SD = 0; Pearson correlation has zero denominator and is undefined.

## Gradient descent
Use Sheet 3 one-weight example: x=[1,2,3], y=[2,4,6], w=0. Loss = mean((wx-y)²). Gradient = 2 mean(x(wx-y)). Initial residual = [-2,-4,-6]; loss = (4+16+36)/3 = 56/3; gradient = 2(-2-8-18)/3 = -56/3.

First update w_new = w - rate × gradient:
- 0.01: w = 0.1866667
- 0.05: w = 0.9333333
- 0.1: w = 1.8666667

After 12 updates, actual losses are 1.77750306, 0.00000523644134 and 1.10225233e-27 respectively. See outputs/loss_history.csv for every weight, gradient and loss. The objective is minimized at w=2. Floating-point values near zero need not be exactly zero.
