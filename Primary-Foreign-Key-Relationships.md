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

    IPopulator populator = this.factory.CreateSqlClientPopulator(
      @"Data Source=.\SqlExpress;Initial Catalog=TestDataFramework;Integrated Security=SSPI;");

    RecordReference<PrimaryTable> primaryReference = populator.Add<PrimaryKeyTable>();

    OperableList<ForeignKeyTable> foreignReferenceSet = 
      populator.Add<ForeignKeyTable>(3, primary);

using (var transactionScope =
          new TransactionScope(TransactionScopeOption.Required,
              new TransactionOptions {IsolationLevel = IsolationLevel.ReadCommitted}))
      {
          populator.Bind();

          // Typical use case: don't commit the transaction. So no transactionScope.Complete() statement.

          {Call your DB data consuming test semantics within the transaction scope if you don't want it to be committed}
      }

    PrimaryTable primary = primaryReference.RecordObject;

    IEnumerable<ForeignKeyTable> foreignSet = 
      foreignReferenceSet.Select(reference => reference.RecordObject);

After the call to Bind, you'll have "primary" with a random string for the key and a random integer for "SomeData",
plus you'll have three (3) elements in "foreignSet" populated with random integers for "SomeData", but with each foreign key property populated with the string value in primary.PrimaryKey.

Composite keys and multiple primary key relationships per foreign key are supported.

The relevant members of IPopulator are:

    OperableList<T> Add<T>(int copies, params RecordReference[] primaryRecordReferences);

    RecordReference<T> Add<T>(params RecordReference[] primaryRecordReferences);

OperableList&lt;T&gt; is an IList&lt;RecordReference&lt;T&gt;&gt;.

You can also use RecordReference.AddPrimaryRecordReference(params RecordReference[] primaryRecordReferences)
