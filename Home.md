This is a unit testing tool. It randomizes values in your classes automatically so you don't need to do data entry.

This tool includes the ability to write out objects to a database for tests which involve data access.

Fastest way to get an object:

    Subject subject = StaticPopulatorFactory.CreateMemoryPopulator().Make<Subject>();

    // Or make five objects:

    IEnumerable<Subject> subjectCollection = 

        StaticPopulatorFactory.CreateMemoryPopulator().Make<SubjectClass>(5);

The above example uses the in-memory populator.

DON'T use the Make() or MakeAndBind() methods with the SQL Server populator unless you know what you are doing. They will write to the database immediately.

Foreign/primary key relationships can be specified. See the section on database population. Currently only SQL Server database is supported.
