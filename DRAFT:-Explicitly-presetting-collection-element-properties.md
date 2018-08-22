```
    Subject aSubject = StaticPopulatorFactory.CreateMemoryPopulator()

        .Add<Subject>()

        .SetList(subject => subject.DeepA.DeepBCollection, 10)

        .Set(deepB => deepB.DeepC.AnInteger, 7)

        .Make();
```
Instances of AnInteger for all 10 elements of DeepBCollection will be set to 7. All other properties will be set to random values.

The default size of a collection when not explicitly set is 5 elements.
Below, aSubject.DeepA.DeepBCollection will have 5 elements and all properties will be set to random values.
```
    Subject aSubject = StaticPopulatorFactory.CreateMemoryPopulator()

        .Add<Subject>().Make();
```

Next example:
```
Subject aSubject = StaticPopulatorFactory.CreateMemoryPopulator()

    .Add<Subject>()

    .SetList(subject => subject.DeepA.DeepBCollection, 10)

    .Skip(3).Take(4)

    .Set(deepB => deepB.DeepC.AnInteger, 7)

    .Make();
```

The size of DeepBCollection is explicitly set to 10 elements.

Elements of DeepBCollection from index 3 to index 6 will have their subproperty DeepC.AnInteger be set to the value 7.
All other properties will be set to random values.