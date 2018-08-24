```
ExclusiveRangeTest subject = StaticPopulatorFactory.CreateMemoryPopulator()
                             .Add<ExclusiveRangeTest>()

    .SetRange(obj => obj.AnInteger, new[] {2, 4, 6, 8})

    .SetRange(obj => obj.AString, new[] {"Yes", "No", "Maybe"})

    .SetRange(obj => obj.AnotherString, () => new [] {"Yes", "No", "Maybe"})

    .Make();
```

The generated value of the given property will be one of the values given in the set. A Lambda can be used as in the third example.