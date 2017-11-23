Dimensions used to evaluate ML algorithms

Inputs:

* High dimension space - curse of high [dimensions](http://www.visiondummy.com/2014/04/curse-dimensionality-affect-classification/). i.e the more dimensions you have the more it specifically describes certain examples. i.e dimensions that describe two people or uses. 
      
     * Problem : overfitting. does well on train set but does not well on test set
     * Solutions : 
           
          1. logistic regression : regularizers - penalize the number of weights/ coefficients or features used
          2. random forest: build alot of shallow trees. this prevents the trees from overfitting. Can only use top 3 variables each time

* Scaling or normalizing inputs - if inputs have different means and std deviation. some algorithms will gravitate towards inputs with larger shifts in absolute values vs relative shifts. (i.e numeric values). Hence we need to scale. Logistic regression we need to scale. Forest do not since each feature is analyzed independently.

* Multi-collinearity. Are variables correlated with each other

ML Recipe
* a) how to split dataset. Get a list of random integers and then get first x indexes
* b) how to do hyper params . Use RandomizedSearchCV.
http://scikit-learn.org/stable/modules/generated/sklearn.model_selection.RandomizedSearchCV.html#sklearn.model_selection.RandomizedSearchCV
http://scikit-learn.org/stable/auto_examples/model_selection/plot_randomized_search.html
* c) one way to debug confusion matrix model
http://scikit-learn.org/stable/auto_examples/model_selection/plot_confusion_matrix.html

Implementation Recipe
* Dataset - import from sql into a pandas dataframe
* Inputs
    * Feature engineering - Transform/scale/augment features. Also fill or remove missing values
    * Feature selection - use SVC to rank features by importance and use select to pick features above threshold. Keep iterating here. data is king for machine learning, tends to underfit.
    * Implementation - create a list of features. One list for numerical. One list for categorical. A list is useful to index into pandas dataframe (New)
* Modeling
    * Use top performing algorithms. Options are linear regression, gradient boosted regression and SVR
    * Use random search to determine hyper params
* Output
    * Eval: Precision and recall
    * Use feature importance to see what variables are important.

Useful tooling
* Creating numpy array. first add training images to list and then use list to create numpy array.
* Ideally, we should have a cheat sheet for python operations

* Partition dataset - Numpy can use index method. for pandas, there is df.sample(frac = x). then can do df.drop(df.sample(frac=x) to get the inverse. each row has an index.
* Feature engineering - for categorical, create dummy variables and replace nulls.  for numeric, remove outliers. It seems for boosted gradient regression we do not need to scale.
* Train model - choose algorithm and then tune hyper params using random search ( New)
* Models - Options are linear regression, gradient boosted regression and SVR
* [Chain](http://scikit-learn.org/stable/modules/feature_selection.html) - i) use all features ii) use random search to tune best model iii) then show feature importance and select best features iv) then retrain model on smaller set of features ( this seems abit extraneous, maybe revisit) v) then evaluation score. Alternatively, from sklearn seems like a) preprocessing using one algo ( i.e SVM) b) then train model using another algo ( i.e random forest). This may need to evaluate what implications are. 
* Evaluation - in practice, we can do 75% of data with random search and 25% to test data. it may be possible that random search already splits data into 3: train, validation and test. random search stops after 10 iterations. Metric is RMSE and also good to see ME to see if model is bias. RMSE / mean to tell relative accuracy. For random search, see hyper params for each model and add to random search.
* Prediction - return mean predicted value and also return upper and lower quantile. the quantile can help provide a range of values. The quantile is produced by performing [quantile](http://scikit-learn.org/stable/modules/generated/sklearn.ensemble.GradientBoostingRegressor.html) regression. Alpha specifies the quantile. ( New)
* Quantile is produced by quantile regression. This can be used to produce a buffer to mitigate risk when deliveries are late.

Algorithm Intuition
* Gradient Boosted Regression. Uses node impurity to determine best split. In regression, this similar to minimizing [sum of square errors](https://towardsdatascience.com/boosting-algorithm-gbm-97737c63daa3).

Resources
1. Good break down of algorithms [Link](https://www.quora.com/Why-does-Gradient-boosting-work-so-well-for-so-many-Kaggle-problems)
2. This explains [gradient boosting](http://blog.kaggle.com/2017/01/23/a-kaggle-master-explains-gradient-boosting/) really well.
3. This explains the curse of [dimensionality](http://www.visiondummy.com/2014/04/curse-dimensionality-affect-classification/) really well