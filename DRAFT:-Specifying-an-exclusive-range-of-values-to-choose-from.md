```
            Subject subject = StaticPopulatorFactory.CreateMemoryPopulator().Add<Subject>()

                .SetRange(obj => obj.AnInteger, new[] {2, 4, 6, 8})

                .SetRange(obj => obj.AString, new[] {"Yes", "No", "Maybe"})

                .SetRange(obj => obj.AnotherString, new[] {() => "Yes", () => "No", () => "Maybe"})

                .SetRange(obj => obj.YetAnotherString, new object[] {"Yes", "No", () => "Maybe"})

                .Make();

```

Generated values will be one of the values given in the set. Lambdas may be used.