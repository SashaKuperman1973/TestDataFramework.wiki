*Deep setting a property on a collection*
```
    Subject aSubject = StaticPopulatorFactory.CreateMemoryPopulator()

        .Add<Subject>()

        .SetList(subject => subject.DeepA.DeepBCollection, 10)

        .Set(deepB => deepB.DeepC.AnInteger, 7)

        .Make();
```
Instances of `AnInteger` for all 10 elements of `DeepBCollection` will be set to 7. All other properties will be set to random values.

*Default size of a collection*
```
    Subject aSubject = StaticPopulatorFactory.CreateMemoryPopulator()

        .Add<Subject>().Make();
```
The default size of a collection when not explicitly set is 5 elements.<br/><br/>
`aSubject.DeepA.DeepBCollection` will have 5 elements and all properties will be set to random values.

*Take and Skip:*
```
Subject aSubject = StaticPopulatorFactory.CreateMemoryPopulator()

    .Add<Subject>()

    .SetList(subject => subject.DeepA.DeepBCollection, 10)

    .Skip(3).Take(4)

    .Set(deepB => deepB.DeepC.AnInteger, 7)

    .Make();
```

The size of `DeepBCollection` is explicitly set to 10 elements.

Elements of `DeepBCollection` from index 3 to 6 will have their subproperty `DeepC.AnInteger` set to 7.
All other properties will be set to random values.

*More than one range:*
```
Subject aSubject = StaticPopulatorFactory.CreateMemoryPopulator()

    .Add<Subject>()

    .SetList(subject => subject.DeepA.DeepBCollection, 20)

    .Skip(3).Take(4)

    .Set(deepB => deepB.DeepC.AnInteger, 7)


    .ParentList

                
    .Skip(10).Take(3)

    .Set(deepB => deepB.DeepC.AnInteger, 13)

    .Make();
```
Property `AnInteger` will be set to 7 from `DeepBCollection` index 3 to 6 and will be set to 13 from index 10 to 12.

*Root / Root List*<br/>
You can get to the root list with the `RootList` property (unless you are on the root list) and you can get to the root object from a list with the `Root` property. 

The `Root` property only exists when the root object is a representation of a single value and not a list, as in <br/>`RecordReference<Subject> aSubject = StaticPopulatorFactory.CreateMemoryPopulator().Add<Subject>()`.

Call `Make()` on the `RecordReference<T>` to get a `Subject` instance.

The root object can be a list, as in <br/> `OperableListEx<Subject> aSubject = StaticPopulatorFactory.CreateMemoryPopulator().Add<Subject>(10)`.

Call `Make()` on the list object of T (`OperableListEx<Subject>` above) to get an instance of `IEnumerable<Subject>` with 10 elements.

There are several possible list object types. Their base class is `OperableListEx<T>`. This class derives from the older `OperableList<T>` for compile time backward compatibility.