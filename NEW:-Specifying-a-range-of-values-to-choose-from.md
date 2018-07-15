```
Subject subject = StaticPopulatorFactory.CreateMemoryPopulator().Add<Subject>()

	.SetRange(obj => obj.AnInteger, new int[] {2, 4, 6, 8})

	.SetRange(obj => obj.AString, new string[] {"Yes", "No", () => "Maybe")

        .Make();
```

Generated values will be one of the values given in the set. Lambdas may be used.