# Student Self-Study And Sleep Duration Optimisation Using Surrogate Regressor
1. This repository contains the source code for developing a student self-study and sleep duration optimisation model that takes a student's academic record, daily activity pattern and target final examination score and provides a viable minimally changed self-study and sleep duration suggestion that can achieve the target examination result. 
2. In this project, a genetic algorithm is used to find the optimal self-study duration and sleep duration, whereas a stacking regressor is used to predict the final examination score of the student based on his academic record and daily activity pattern.
3. This is a personal side project built on the foundational knowledge gained from CDS503 Machine Learning and CCS516 Computational Intelligence at School of Computer Sciences, Universiti Sains Malaysia.
4. The resultant self-study and sleep duration optimiser will be deployed on my portfolio website, which is a static website available from https://chankhaishen2.github.io/My-Website/myAIPlayground.html

# Final examination score regressor
1. The final examination score regressor is trained on a realistic synthetic dataset originated from https://www.kaggle.com/datasets/dakshbhalala/student-performance-grade-prediction
2. The target variable, final examination score, is predicted based on 10 variables:
- Daily self-study duration
- Class attendance percentage
- Daily sleeping duration
- Assignment score
- Quiz score
- Mid-term score
- Previous backlog
- Previous grade point average (GPA)
- Have / Do not have access to internet
- Weekly extra-curricular activity duration
3. Four classical machine learning models and three ensemble models are compared based on their mean average error (MAE) and root mean squared error (RMSE).
4. The best configuration of each regressor after hyperparameter tuning is as below:

| Regressor | Mean average error | Root mean squared error |
| --- | --- | --- |
| Decision tree regressor | 8.880 | 11.134 |
| k nearest neighbours | 8.733 | 10.972 |
| Multi-layer perceptron | 8.527 | 10.724 |
| Support vector regressor with linear kernel | 8.518 | 10.713 |
| Voting ensemble (multi-layer perceptron + support vector regressor) | 8.520 | 10.715 |
| Stacking ensemble (support vector regressor + decision tree regressor -> ridge regressor final estimator) | 8.516 | 10.710 |
| Random forest regressor | 8.611 | 10.823 |

5. So, the best performing final examnination score regressor is the stacking regressor and it is chosen to be used in the genetic algorithm optimiser.

# Student self-study and sleep duration optimiser using genetic algorithm
1. The student self-study and sleep duration optimisation problem is framed as a constrained continous minimisation problem.
2. Self-study duration and sleep duration are formulated as two real-number genes, with ranges between 0.0 and 10.0, and 4.0 and 10.0 respectively.
3. The goal of the genetic algorithm model is to find the optimal genes that minimise the total penalty. The details of the penalty is as below:

| Penalty | Weight |
| --- | --- |
| Difference between the predicted final examnination score and the target final examination score | 7.5 |
| Change in self-study duration | 3.0 |
| Change in sleep duration | 3.0 |
| Sleep deficit (how much lower than 6.5 hours) | 8.0 |
| Overstudy (how much higher than 8.0 hours) | 6.0 |
| Viability (how much the total duration of school time, extra-curricular activities, self-study, sleep, time-on-road and family time exceeding 24 hours) | 10.0 |

4. The parent selection method is tournament selection, where the tournament size is tuned through parameter tuning, whereas the survivor selection method is delete-oldest, where only the individuals in the current generation survive. 
5. The best individual is kept in the hall of fame, and it is not subjected to evolution. The hall of fame size is fixed as 1, which means the universal best solution across all generations is kept and recalled when the genetic algorithm ends. 
6. The crossover method is simulated binary crossover, whereas the mutation method is polynomial bounded mutation, where the individual mutation probability is 1/2.
7. To maintain a browser-friendly genetic algorithm optimiser for deployment on my personal portfolio, which is a static website, the population size and the maximum number of generations are fixed at 100 and 150 respectively. In other words, the maximum number of evalaution is fixed at 15000.
8. The best parameters, after tuning using three different student profiles (high performer, average performer and low performer), are as below:

| Parameter | Values tested | Best value |
| --- | --- | --- |
| Crossover probability | 0.75, 0.85, 0.95 | 0.95 |
| Mutation probability | 0.15, 0.30, 0.50 | 0.50 |
| Tournament size | 3, 5, 8 | 3 |

9. So, the final parameters selected for the genetic algorithm is crossover probability of 0.95, mutation probability of 0.50 and tournament size of 3.

# Files
1. "train student performance regressor.ipynb" contains the source code for training the final examination score regression model, whereas "genetic_algorithm.ipynb" contains the source code for developing the student self-study and sleep duration optimisation model.
2. "student_performance.csv" and "student_performance_preprocessed.csv" are the original and pre-processed dataset used to train the final examination regression model.
3. "all_metrics.csv" stores the regression performance across five seeds for the regression algorithms that requires a random seed, i.e. decision tree regressor, multi-layer perceptron regressor, stacking regressor and random forest regressor. 
4. "decision_tree_regressor.onnx", "decision_tree_regressor_scaled.onnx", "k_neighbors_regressor.onnx", "support vector regressor.onnx" multi_layer_perceptron_regressor.onnx", "random_forest_regressor.onnx", "stacking_regressor.onnx" and "voting_regressor.onnx" are the models trained for final examination regression.
5. "Graph of fitness against generations.png" is a graph plotted to show the convergence over 150 generations when running the genetic algorithm on one dummy student's case.
