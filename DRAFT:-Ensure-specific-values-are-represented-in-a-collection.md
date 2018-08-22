*Guarantee values - by fixed quantity*
```
Subject subject = StaticPopulatorFactory.CreateMemoryPopulator()
                
    .Add<Subject>()

    .SetList(s => s.DeepA.StringCollection, 15)

    .Skip(2).Take(6).GuaranteeByFixedQuantity(new[] { "Hello", "Goodbye" }, 4)
                
    .ParentList
                
    .Skip(10).Take(4).GuaranteeByFixedQuantity(new [] {"Greetings", "Fairwell"}, 3)
                
    .Make();
```
Four out of the 6 elements from index 2 to 7 of `StringCollection` will be set to either "Hello" or "GoodBye", with both "Hello" and "Goodbye" occurring at least once.

Three of the 4 elements from 10 to 13 of `StringCollection` will be set to either "Greetings" or "Fairwell", with both "Greetings" and "Fairwell" occurring at least once.

All other properties will be set to a random value.

If there are fewer elements available in the range selected than are requested, an exception will be thrown. If `Take` and `Skip` are not used then the range is all the elements requested for the collection. In the above example, `StringCollection` is set to 15 elements.

The parameter for the fixed quantity is optional. If omitted then the number of guaranteed values present in the request set is taken.

*Guarantee values - by percentage*
```
```