```
    Subject aSubject = StaticPopulatorFactory.CreateMemoryPopulator()

        .Add<Subject>()

        .SetList(subject => subject.DeepA.DeepBCollection, 10)

        .Set(deepB => deepB.DeepC.AnInteger, 7)

        .Make();
```
Instances of AnInteger for all 10 elements of DeepBCollection will be set to 7.
```

