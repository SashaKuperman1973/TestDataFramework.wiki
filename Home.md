This is a unit testing tool. 

It randomizes values in your classes so you don't need to do data entry.
It includes the ability to write out objects to a database for tests which involve data access.

Fastest way to get an object:
```
    Subject subject = StaticPopulatorFactory.CreateMemoryPopulator().Make<Subject>();

    // Or make five objects:

    IEnumerable<Subject> subjectCollection = 

        StaticPopulatorFactory.CreateMemoryPopulator().Make<Subject>(5);
```

Use the populator to populate a few types:
```
    IPopulator populator = StaticPopulatorFactory.CreateMemoryPopulator();

    Foo foo = populator.Make<Foo>();

    Bar bar = populator.Make<Bar>();

    IEnumerable<Subject> subjectCollection = populator.Make<Subject>(7);
```
The above examples use the in-memory populator.

**DON'T use the Make() or MakeAndBind() methods with the SQL Server populator unless you know what you are doing. They will write to the database immediately. See the section on database population for usage.**

Foreign/primary key relationships can be specified. Currently only SQL Server database is supported, in addition to the in-memory populator.
