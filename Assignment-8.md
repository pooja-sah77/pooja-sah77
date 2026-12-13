Linear Regression
1. Definition
Linear Regression is a supervised machine learning and statistical technique used to find the relationship between two or more variables. It is used to predict the value of a dependent variable based on an independent variable.

It represents the relationship between variables using a straight line.

Example: Predicting a student's marks based on the number of hours they study.
2. Formula of Linear Regression
The general formula is:
\[
\boxed{\hat{y}=b_0+b_1x}
\]

Where:
- \(\hat{y}\) = Predicted value (dependent variable).
- \(b_0\) = Intercept (starting value).
- \(b_1\) = Slope (change in y for one-unit change in x).
- \(x\) = Independent variable.
Example:
\[
\hat{y}=10+5x
\]

If a student studies for 4 hours:
\[
\hat{y}=10+5(4)=30
\]

Therefore, the predicted marks are 30.
3. Applications of Linear Regression
1. Education: Predicting students' marks based on study hours.
2. Business: Predicting future sales based on previous sales data.
3. Healthcare: Studying the relationship between age and blood pressure.
4. Real Estate: Predicting house prices based on house size.
5. Finance: Predicting income and financial trends.
4. Optimization (Error)
Optimization in Linear Regression is the process of finding the best-fit line by minimizing the difference between actual values and predicted values.

This difference is called Error or Residual.
\[
Error = Actual\ Value - Predicted\ Value
\]

Mean Squared Error (MSE):

MSE is used to calculate the average of the squared differences between actual and predicted values.
\[
\boxed{MSE=\frac{1}{n}\sum_{i=1}^{n}(y_i-\hat{y}_i)^2}
\]

Where:
- \(n\) = Total number of observations.
- \(y_i\) = Actual value.
- \(\hat{y}_i\) = Predicted value.
Steps of Optimization:
1. Collect the dataset.
2. Calculate predicted values using the regression equation.
3. Calculate the error between actual and predicted values.
4. Calculate the Mean Squared Error (MSE).
5. Adjust the model parameters to reduce the error.
6. Repeat until the error becomes as small as possible.
Goal: To minimize the error and find the best-fit regression line.
