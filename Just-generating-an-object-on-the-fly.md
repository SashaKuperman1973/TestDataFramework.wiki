There are two flavors of methods that make an object on the fly.
They are Make() and BindAndMake().

BE CAREFUL CALLING Make() AND BindAndMake() WITH AN SQL CLIENT POPULATOR AS THESE METHODS WILL INVOKE DATABASE WRITE OPERATIONS AS SOON AS THEY ARE CALLED. 

These methods are more designed to work with the in-memory populator.

Make() will attempt to generate the current object being requested. It's easier to show this with an example:

    public class MyClass
    {
        public int A { get; set; }

        public string B { get; set; }
    }

    IPopulator populator = StaticPopulatorFactory.CreateMemoryPopulator();

    MyClass sample = populator.Add<MyClass>().Make();

The variable 'sample' will be populated.

This will work when you are requesting a set of objects too:

    IEnumerable<MyClass> samples = populator.Add<MyClass>(5).Make();

The variable 'samples' will have five elements of MyClass.

You can use referential/referential integrity semantics here too. However, it won't be enforced if you're referencing a primary key table together with the Make() method if the value for the primary key table hasn't yet been generated through a Bind() method.

This example, however, will work:

    RecordReference<PrimaryKeyTable> primaryRecord = populator.Add<PrimaryKeyTable>();

    populator.Bind();

    ForeignKeyTable foreign = populator.Add<ForeignKeyTable>(primaryRecord).Make();

Note that supplying an integer to the Add method returns an OperableList<T> (an IList<T>).

As mentioned elsewhere in the documentation, calling IPopulator.Bind() on the in-memory populator will cause the RecordReference<T> above to be populated with an object of type T. You may retrieve the generated value from RecordReference<T>.RecordObject property.

To make this less cumbersome there are the BindAndMake() methods. They will bind (generate) the values of the previously added references then return the value itself for the target of the BindAndMake() call. It is shorthand for calling IPopulator.Bind(), then Make(), on a record reference or OperableList (an IList) of references.

Example:

    RecordReference<PrimaryKeyTable> primaryRecord = populator.Add<PrimaryKeyTable>();

    RecordReference<MyClass> myObject = populator.Add<MyClass>();

    ForeignKeyTable foreign = populator.Add<ForeignKeyTable>(primaryRecord).BindAndMake();

After BindAndMake() on the last line, the RecordObject property of primaryRecord and myObject will have generated values for their requested types.

Variable 'foreign' will be populated along with foreign keys defined there that reference primary keys from primaryRecord.RecordObject.

It is OK to pepper your population code with Make() or BindAndMake() calls in between calls to the Add<T> method. Just remember that objects requested via Add<T>, without a Make() will not be populated until you call IPopulator.Bind().

As stated above, these methods are more designed to work with the in-memory populator. I did not create them with database semantics in mind. Basically for an Sql populator you'll be calling persistence semantics for one record at a time, or a set of OperableList<T> records at a time, in the case of Make(). For BindAndMake() it's the same as calling IPopulator.Bind() then retrieving the value for the target of BindAndMake().
