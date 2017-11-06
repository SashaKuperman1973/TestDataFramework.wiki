This is a unit testing tool. It randomizes values in your classes automatically so you don't need to do data entry.

This tool includes the ability to write out objects to a database for tests which involve data access.

To get an object value quickly on the fly:

    IPopulator populator = StaticPopulatorFactory.CreateMemoryPopulator();

    SubjectClass subject = populator.Add<SubjectClass>().Make();

    // Or

    // Makes five objects
    IEnumerable<SubjectClass> subjectSet = populator.Add<SubjectClass>(5).Make();

The above example uses the in-memory populator.

DON'T use the Make() or MakeAndBind() methods with the SQL Server populator unless you know what you are doing. They will write to the database immediately.

See the page "Just generating a value on the fly" for more details.

Foreign/primary key relationships can be specified and are respected. Currently only SQL Server is supported, plus the option to generate in-memory objects only.

Using an uncommitted transaction scope makes it possible for data written to a database to be temporary only. New implementations of the persistence layer can be created to support additional database systems or any other persistence medium.

Here's a basic usage of the in-memory populator:
    
    using TestDataFramework.Factories;
    using TestDataFramework.Populator.Concrete;
    using TestDataFramework.Populator.Interfaces;
    ...
    IPopulator populator = StaticPopulatorFactory.CreateMemoryPopulator();

    OperableList<SubjectClass> subjectReferences = populator.Add<SubjectClass>(10);

    populator.Bind();

    IEnumerable<SubjectClass> populatedCollection = 
        subjectReferences.Select(reference => reference.RecordObject);

Then do what you want with your populated collection. Only properties with a public getter and setter will be populated, and only supported types.

OperableList&lt;T&gt; is an IList&lt;RecordReference&lt;T&gt;&gt;.

The argument to populator.Add<T>() is the number of elements that you want of that type in your collection.
Call Add as many times as you want before calling populator.Bind().

To create a single object (per call to Add<T>())

    RecordReference<SubjectClass> reference = 
        populator.Add<SubjectClass>()    // No numeric argument to Add method

    populator.Bind();

    SubjectClass subject = reference.RecordObject;
