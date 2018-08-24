*Basic:*
```
IEnumerable<Subject> subjectCollection = StaticPopulatorFactory.CreateMemoryPopulator()

    .Add<Subject>(5)
                
    .Set(m => m.DeepA.TextA, "Foo")

    .Make();

```
Instead of explicitly setting list elements, we set subproperties of elements.
This returns a collection of 5 Subjects. All `Subject.DeepA.TextA` properties are set to "Foo".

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
Here we take this first 10 `DeepBCollection` elements and operate on each of those elements' `DeepC.ATextProperty`.
We randomly set 2 of the elements to "Foo" and "Bar", then set 40% = 4 of the elements to "Stop" and "Go". Each of the requested strings must occur at least once in the specified range of 10 elements.

Next we call the `OperableList` property which changes the context back to the sublist of 10 elements.
The `ParentList` call after that changes the context back to the initial `DeepBCollection` of 20 elements.

Then the last 10 elements of have `DeepBCollection` have subproperty `DeepC.AnInteger` set to the value 7.