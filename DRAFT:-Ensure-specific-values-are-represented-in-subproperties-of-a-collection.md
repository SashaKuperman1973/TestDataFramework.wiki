*Picking ranges and setting their properties:*
```
Subject subject = StaticPopulatorFactory.CreateMemoryPopulator()

    .Add<Subject>()

    .SetList(m => m.DeepA.DeepBCollection, 20)
                
    .Take(10).Set(m => m.DeepC.ATextProperty)

        .GuaranteePropertiesByFixedQuantity(new[] { "Foo", "Bar" })

        .GuaranteePropertiesByPercentageOfTotal(new [] {"Stop", "Go"}, 40)

    .OperableList
    .ParentList
                
    .Skip(10).Take(3).Set(m => m.DeepC.AnInteger, 7)

    .Make();
```
Here we take the first 10 elements of `DeepBCollection`. Then we change the context to `DeepC.ATextProperty` and operate on that subproperty for each of the 10 `DeepBCollection` elements.

We randomly set 2 of the `ATextProperty` element properties to "Foo" and "Bar", then set 40% = 4 of the elements to "Stop" and "Go". Each of the requested strings must occur at least once in the specified range of 10 elements.

Next we call the `OperableList` property which changes the context back to the sublist of 10 elements.
The `ParentList` call after that changes the context back to the initial `DeepBCollection` of 20 elements.

Then we skip the first 10 elements of the original `DeepBCollection` and set `DeepC.AnInteger` to 7 on the next three elements.