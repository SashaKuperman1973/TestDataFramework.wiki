*BindAndMake:*
```
IPopulator populator = StaticPopulatorFactory.CreateMemoryPopulator();

RecordReference<Foo> fooRecordReference = populator.Add<Foo>()
                                          .Set(m => m.Text, "Some text");

Bar bar = populator.Add<Bar>().BindAndMake();
```

*Make:*
```
IPopulator populator = StaticPopulatorFactory.CreateMemoryPopulator();

RecordReference<Foo> fooRecordReference = populator.Add<Foo>();

IEnumerable<Bar> barCollection = populator.Add<Bar>(5)
                                 .Set(m => m.Text, "Some text").Make();
```
