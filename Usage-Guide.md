NeatUtils is meant to be a collection of useful functions mostly centered around ML and Data Science.

### Usage
+ Getting ML Estimators in short form/abbreviation
+ Getting the Full Name of Shortened/Abbreviated ML Estimators

#### Long Name to Short Name of ML Estimator
+ The `get_abbrev(estimator_name,estimator_type)`
+ Using the `get_abbrev()` you can get the short form which is usually an abbreviation or a common short hand that most Data Scientist and ML Developers used.
+ It takes two argument, a required argument for the estimator name (in the long form) and an optional argument for the type or category of ML estimator.The types or categories include;
   - classification
   - regression
   - anomaly
   - clustering
   - nlp
+ By default the estimator_type is set to 'all' which searches for all the various ML estimators and returns their short form when found.
 
 

```python
>>> import neatutils
>>> neatutils.get_abbrev('Logistic Regression')
lr
```

+ You can also specify the type
```python
>>> import neatutils
>>> neatutils.get_abbrev('Logistic Regression','classification')
lr
```
+ If no result is found, it returns False.

### Short Name/Abbrev to Long/Full Name of ML Estimator
+ get_fullname(estimator_name)
+ With the `get_fullname()` we can get the full name of an already abbreviated ML Estimator. This is like the reverse of the
`get_abbrev()` function

```python
>>> import neatutils
>>> neatutils.get_fullname('lr')
'Logistic Regression'
```

#### To Do
+ A CLI
+ Awesome List as part of the utils
