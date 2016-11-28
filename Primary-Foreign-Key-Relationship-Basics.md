    public class PrimaryKeyTable
    {
      [PrimaryKey]
      public string PrimaryKey { get; set; }

      public int SomeData { get; set; }
    }

    public class ForeignKeyTable
    {
      [ForeignKey(typeof(PrimaryKeyTable), nameof(PrimaryKeyTable.PrimaryKey))]
      public string ForeignKey { get; set; }

      public int SomeData { get; set; }
    }

    IPopulator populator = StaticPopulatorFactory.CreateMemoryPopulator();

    RecordReference<PrimaryTable> primaryReference = populator.Add<PrimaryKeyTable>();

    OperableList<ForeignKeyTable> foreignReferenceSet = 
      populator.Add<ForeignKeyTable>(3, primary);

    populator.Bind();

    PrimaryTable primary = primaryReference.RecordObject;

    IEnumerable<ForeignKeyTable> foreignSet = 
      foreignReferenceSet.Select(reference => reference.RecordObject);

After the call to Bind, at the end of this snippet, you'll have "primary" with a random string for the key and a random integer for "SomeData",
plus you'll have three (3) elements in "foreignSet" populated with random integers for "SomeData", but with each foreign key property populated with the string value in primary.PrimaryKey.

Composite keys and multiple primary key relationships per foreign key are supported.

The relevant members of IPopulator are:

    OperableList<T> Add<T>(int copies, params RecordReference[] primaryRecordReferences);

    RecordReference<T> Add<T>(params RecordReference[] primaryRecordReferences);

OperableList&lt;T&gt; is an IList&lt;RecordReference&lt;T&gt;&gt;.

You can also use RecordReference.AddPrimaryRecordReference(params RecordReference[] primaryRecordReferences)

See [Sql Server Data Population Basics](https://github.com/SashaKuperman1973/TestDataFramework/wiki/Sql-Server-Data-Population-Basics) for more details.