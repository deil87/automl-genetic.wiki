### Description:
Implement part of the autoML's algorithm, namely, method of detection type of a problem at hand: classification vs. regression. 

Implementation should be on top of Apache Spark. 

Depending on whether input dataset is big or not suggest different approaches to tackle this task. In case of big dataset some heuristics could be applied to get a good enough estimation of cardinality(type) of a dependant variable.

### Signature and interfaces:

Signature of the method should be close to the following:

``` 
def categoricalOrContinuous(df: DataFrame, isDataBig: Boolean): String = {
     // TODO
 }
```


### Implementation details:
   // To be filled by assignee