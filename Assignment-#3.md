### Description:
Implement three additional splitting strategies for multi-evolution process of searching best template. 

Explain relative benefits and drawbacks of each of the strategy in a  written form.  

### Signature and interfaces:

You will need to add implementations for the following trait:

``` 
trait TimeBoxesStrategy {
  var timeLimit: Long
  var numRanges: Int
  def durations: Seq[Long]
}
```

As an example see EqualEvolutionsStrategy. 

### Implementation details:
_Note that durations should represent time from the beginning of whole search process until the end of time box. For example splitting 10 sec maxTime period into 5 subranges with EqualEvolutionsStrategy will result in next time boxes: Seq(2000, 4000, 6000, 8000, 10000)_ 
  
// To be filled by assignee

### Strategy #1
   //benefits and drawbacks
### Strategy #2
   //benefits and drawbacks
### Strategy #3
   //benefits and drawbacks