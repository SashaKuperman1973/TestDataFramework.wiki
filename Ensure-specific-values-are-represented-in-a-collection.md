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

**Note: The Guarantee methods are overloaded to also accept lambdas, and mixed values and lambdas, as in:**

`.GuaranteeByFixedQuantity(new Func<string>[] { () => "Hello", () => "Goodbye" }, 4)`

`.GuaranteeByFixedQuantity(new object[] { (Func<string>)(() => "Greetings"), "Fairwell"}, 3)`

**You lose some type safety with these forms**

Three of the 4 elements from 10 to 13 of `StringCollection` will be set to either "Greetings" or "Fairwell", with both "Greetings" and "Fairwell" occurring at least once.

All other properties will be set to a random value.

If there are fewer elements available in the range selected than are requested, an exception will be thrown. If `Take` and `Skip` are not used then the range is all the elements requested for the collection. In the above example, `StringCollection` is set to 15 elements.

The parameter for the fixed quantity is optional. If omitted then the number of guaranteed values present in the request set is taken.

*Guarantee values - by percentage*
```
Subject subject = StaticPopulatorFactory.CreateMemoryPopulator()

    .Add<Subject>()

    .SetList(s => s.DeepA.StringCollection, 25)

    .GuaranteeByFixedQuantity(new[] { "Hello", "Goodbye" }, 20)

    .Make();
```
Twenty percent of the 25 elements of the `StringCollection` collection will be set to either "Hello" or "GoodBye", with each occurring at least once. There will be 5 of these values in the collection, randomly dispersed. The rest of the properties and subproperties of Subject will be set to random values.

The percentage parameter is optional. The default is 10%.

If there are too few elements to guarantee population up to the requested percentage or the default, an exception will be thrown.

*Mixing fix quantity and percentage*
```
Subject subject = StaticPopulatorFactory.CreateMemoryPopulator()

    .Add<Subject>()

    .SetList(s => s.DeepA.StringCollection, 25)

    .Skip(2).Take(10).GuaranteeByPercentageOfTotal(new[] { "Hello", "Goodbye" }, 20)

    .ParentList

    .Skip(12).Take(8).GuaranteeByFixedQuantity(new[] { "Greetings", "Fairwell" }, 3)

    .Make();
```
Two values are guaranteed to be one of "Hello" or "Goodbye", respectively, from index 2 to 11.
Three values from index 12 to 19 are guaranteed to be one of "Greetings" or "Fairwell".
All requested values will be present in the given range at least once.