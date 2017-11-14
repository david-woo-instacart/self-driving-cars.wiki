
* Pandas data frame is very similar to R data frames
* Pandas is built on top of numpy. is a high level concept framework. similar concept to keras is to tensorflow

* Some useful rules of thumb. () = function, [] = index into array
* Exploration
     * pd.columns
* Aggregations
     * pd.groupby('cols').agg({col:metric, col:metric})
* Casting variables
     * pd['col'].astype('category')
* Remove from list
     * list.remove
* Useful Operations
     * Filter
       * Rows df[(df['col'] == value) & (df['col1' == value)]
       * Cols df[list_of_col]]
           
     * Group by 
           * df.groupby(list_of_col)
     * Aggregations
           * df.groupby().agg({'col':list_of_agg,'col':list_of_agg})
     * Joins
           * pd.merge(df1,df2,on='col1',how='left')
     * Unions
           * pd.concat(df1,df2)
* Some useful data explorations
* Response variable - plot to see what range of values are. are the range of values what you expect
* Plot relationship between response variable and predictors. Are the relationships linear, log-linear, non-linear?
* Are they numeric or categorical?
* Are there missing values?
* Do we needs to standardize variables? (StandardScaler)
* Some useful commands i like : 
* describe() - quick show of columns and values
* is null to check nulls
* plot.hist or plot.scatter to see quick plots of variables
* df.['col'] to quickly index into dataframe
* df.group_by to group by columns
* df.sum, df.median to do quick calculations on columns
* df.fillna(value) to quickly fill values of column



Resources
* [Comparison](https://pandas.pydata.org/pandas-docs/stable/comparison_with_r.html) of R data frame and pandas commands 