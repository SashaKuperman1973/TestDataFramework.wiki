```
Subject subject = StaticPopulatorFactory.CreateMemoryPopulator()
                
    .Add<Subject>()

    .SetList(s => s.DeepA.StringCollection, 15)

    .Skip(2).Take(6).GuaranteeByFixedQuantity(new[] { "Hello", "Goodbye" }, 4)
                
    .ParentList
                
    .Skip(10).Take(4).GuaranteeByFixedQuantity(new [] {"Greetings", "Fairwell"}, 3)
                
    .Make();
```