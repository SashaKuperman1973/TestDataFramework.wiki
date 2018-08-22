```
Subject subject = StaticPopulatorFactory.CreateMemoryPopulator()

    .Add<Subject>()

    .SetList(s => s.DeepA.StringCollection, 25)

    .Skip(2).Take(10).GuaranteeByPercentageOfTotal(new[] { "Hello", "Goodbye" }, 20)

    .ParentList

    .Skip(12).Take(8).GuaranteeByFixedQuantity(new[] { "Greetings", "Fairwell" }, 3)

    .Make();
```

