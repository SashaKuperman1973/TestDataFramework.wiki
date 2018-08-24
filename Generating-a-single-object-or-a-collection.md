### Populate a single object
```
Subject aSubject = StaticPopulatorFactory.CreateMemoryPopulator().Make<Subject>();
```

### Populate a collection of 5 objects
```
IEnumerable<Subject> subjectCollection = 
                   StaticPopulatorFactory.CreateMemoryPopulator().Make<Subject>(5);
```

The public read/write properties of the object graph for the Subject class will be populated with random data.

Important: Circular references are handled by not populating a property that would cause one. The other properties will still be populated. No error or exception occurs when there is a circular reference.

**Be careful calling Make() and BindAndMake() with an SQL Client Populator as these methods will invoke database write operations as soon as they are called!**