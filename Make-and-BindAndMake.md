*BindAndMake:*
```
IPopulator populator = StaticPopulatorFactory.CreateMemoryPopulator();

RecordReference<Foo> fooRecordReference = populator.Add<Foo>();

Bar bar = populator.Add<Bar>().BindAndMake();
```
`fooRecordReference.RecordObject` will return a populated Foo object.
`bar` will be a populated object.

`BindAndMake` will populate all objects requested from the populator up to the point at which it is called.

*Make:*
```
IPopulator populator = StaticPopulatorFactory.CreateMemoryPopulator();

RecordReference<Foo> fooRecordReference = populator.Add<Foo>();

IEnumerable<Bar> barCollection = populator.Add<Bar>(5)
                                 .Set(m => m.Text, "Some text").Make();
```
`barCollection` will be populated, with all elements having property `Text` set to "Some text".

However, `fooRecordReference` will not be populated. `fooRecordReference.RecordObject` will be null.

`Make` only operates on the current object requested from the populator and its object graph.