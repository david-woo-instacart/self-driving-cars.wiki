
* Pandas data frame is very similar to R data frames
* Pandas is built on top of numpy. is a high level concept framework. similar concept to keras is to tensorflow

* Some useful rules of thumb. () = function, [] = index into array
* Exploration
     * pd.columns
* Casting variables
     * pd['col'].astype('category')
* Remove from list
     * list.remove
* Useful Operations
     * Filter
       * Rows df[(df['col'] == value) & (df['col1' == value)]
       * Cols df[list_of_col]]
       * Using loc: .loc['2010-08-10'] filter for time series
       * Using loc: .loc[df['col']==value]
       * Using loc: uses an index to slice. either row index or col index
          
     * Group by 
       * df.groupby(list_of_col)
       * df.groupby (df2['col1']). Group by another dataframe, this is useful if another dataframe is like a mapping table.
     * Aggregations
       * df.groupby().agg(['agg1','agg2']). Aggregate all columns by multiple aggregations.
       * df.groupby().agg({'col':list_of_agg,'col':list_of_agg}) Aggregate specific columns by specific aggregations.
       * df.groupby().transform(). This partitions by the columns in the group by and then does the aggregation. So rows are still preserved and values are attached. i.e like showing the median across groups.
       * df.groupby().transform(custom_agg). Can define your own function and pass this in. _**This might be likely something I would test**_
       * df.groupby().transform(custom_agg). Can define your own function and pass this in. _**This might be likely something I would test**_
       * df.groupby().filter()
       * df.map({True:value,False:value}). This is like ifelse in R.
       * df.groupby[series from other dataframe,'col']
     * Joins
       * In python, there are merge and join. merge allow joins across multiple columns, this is my preference. choosing the function with more flexibility.
       * **pd.merge** (df1, df2, on=['col1','col2'], right_on='col1', left_on='col2', how='left')
       * **pd.merge_ordered**. this is useful when there is an date column. pd.merge_ordered (df1, df2, on=['col1','col2'], how='left')
       * **pd.merge_of**. This is useful when there are datasets with diff time frequency. i.e yearly and monthly. it joins monthly where year ( start date) is less than the month. pd.merge_asof (df1, df2, left_on='col1', right_on='col2')
     * Unions
       * pd.concat(df1,df2)
     * Plotting
       * pd.plot(subplots=True,kind = ['box','hist'])
     * Timeseries and chaining
       * Indexing. Index is the secret sauce. pd.to_datetime('col'). df.set_index('col',inplace = ' True'
       * df.resample('D').max() , get the max per day
       * df.rolling(window=10).mean() , get rolling average




Strategies:
* Time series prediction
   * Ah-ha moment for me was framing the problem, are there early signals to determine if an earthquake is going to happen. similar in SDC can we correlate certain events with incidents. An idea is forming a transition state matrix or markov chain where t0, t-1,t-2 and have aggregate metrics #, distance, time ( space - time metrics)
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
* Useful courses
https://www.datacamp.com/courses/merging-dataframes-with-pandas
* Cheat sheet for pandas
https://github.com/pandas-dev/pandas/blob/master/doc/cheatsheet/Pandas_Cheat_Sheet.pdf