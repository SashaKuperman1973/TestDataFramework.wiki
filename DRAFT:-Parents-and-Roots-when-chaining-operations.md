*Basics:*
```
Subject subject = StaticPopulatorFactory.CreateMemoryPopulator()

    .Add<Subject>()

    .SetList(s => s.DeepA.StringCollection, 25)

    .Skip(2).Take(10).GuaranteeByPercentageOfTotal(new[] { "Hello", "Goodbye" }, 20)

    .ParentList

    .Skip(12).Take(8).GuaranteeByFixedQuantity(new[] { "Greetings", "Fairwell" }, 3)

    .Make();
```
`StringCollection` will consist of 25 elements. 

The first `Skip...Take` clause will result in a sublist. 

The `ParentList` property will return the list present after the `SetList` call again. Both `Skip...Take` clauses operate on the same initial list instance in this case.

Five instances of "Hello" and "Goodbye" will be distributed randomly in the `StringCollection` from index 2 to index 11, each string appearing at least once.

Three instances of "Greetings" and "Fairwell" will be distributed randomly from index 12 to index 19, each string appearing at least once.