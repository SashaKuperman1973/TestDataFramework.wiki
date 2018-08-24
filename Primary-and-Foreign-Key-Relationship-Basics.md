```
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

    OperableListEx<ForeignKeyTable> foreignReferenceSet = populator.Add<ForeignKeyTable>(
                                                             3, primaryReference);


    populator.Bind();

    PrimaryTable primary = primaryReference.RecordObject;

    IEnumerable<ForeignKeyTable> foreignSet = foreignReferenceSet.RecordObjects;
```
After the call to Bind, at the end of this snippet, you'll have `primary` with a random string for the key and a random integer for `PrimaryKeyTable.SomeData`.

You'll also have three (3) elements in `foreignSet` populated with random integers for `ForeignKeyTable.SomeData`, but with each `ForeignKeyTable.ForeignKey` property populated with the string value in `primary.PrimaryKey`.

The relevant members of IPopulator are:

    OperableListEx<T> Add<T>(int copies, params RecordReference[] primaryRecordReferences);

    RecordReference<T> Add<T>(params RecordReference[] primaryRecordReferences);

OperableListEx&lt;T&gt; is an IList&lt;RecordReference&lt;T&gt;&gt;.

You can also use `RecordReference.AddPrimaryRecordReference(params RecordReference[] primaryRecordReferences)`

See [Sql Server Data Population Basics](https://github.com/SashaKuperman1973/TestDataFramework/wiki/Sql-Server-Data-Population-Basics) for more details on the primary and foreign key attributes.

### Composite keys and multiple primary key relationships per foreign record

*Types:*
```
    public class PrimaryKeyTableA
    {
      [PrimaryKey]
      public string PrimaryKey1OfA { get; set; }

      [PrimaryKey]
      public string PrimaryKey2OfA { get; set; }

      public int SomeDataOfA { get; set; }
    }


    public class PrimaryKeyTableB
    {
      [PrimaryKey]
      public string PrimaryKeyOfB { get; set; }

      public int SomeDataOfB { get; set; }
    }


    public class ForeignKeyTable
    {
      [ForeignKey(typeof(PrimaryKeyTableA), nameof(PrimaryKeyTableA.PrimaryKey1OfA))]
      public string ForeignKeyAPart1 { get; set; }

      [ForeignKey(typeof(PrimaryKeyTableA), nameof(PrimaryKeyTableA.PrimaryKey2OfA))]
      public string ForeignKeyAPart2 { get; set; }

      [ForeignKey(typeof(PrimaryKeyTableB), nameof(PrimaryKeyTableB.PrimaryKeyOfB))]
      public string ForeignKeyB { get; set; }

      public int SomeData { get; set; }
    }
```


*Population:*
```
	IPopulator populator = this.factory.CreateMemoryPopulator();



	OperableListEx<PrimaryKeyTableA> primaryA = populator.Add<PrimaryKeyTableA>(2);

	OperableListEx<PrimaryKeyTableB> primaryB = populator.Add<PrimaryKeyTableB>(2);



	OperableListEx<ForeignKeyTable> foreignA = populator.Add<ForeignKeyTable>(2, 
                                                   primaryA[0], primaryB[0]);

	OperableListEx<ForeignKeyTable> foreignB = populator.Add<ForeignKeyTable>(2);



	foreignB.ToList().ForEach(foreign => foreign.AddPrimaryRecordReference(
                                               primaryA[1], primaryB[1]));

	RecordReference<ForeignKeyTable> foreignC = populator.Add<ForeignKeyTable>(
                                                      primaryA[1], primaryB[0]);

	OperableListEx<ForeignKeyTable> foreignD = populator.Add<ForeignKeyTable>(2, 
                                                   primaryA[1], primaryB[0]);


	populator.Bind();
```
After the call to IPopulator.Bind() values will be populated and key relationships will be respected:

foreignA -> primaryA[0] and primaryB[0]  
foreignB -> primaryA[1] and primaryB[1]

foreignC -> primaryA[1] and primaryB[0]

foreignD[0] -> primaryA[1] and primaryB[0]<br/>
foreignD[1] -> primaryA[1] and primaryB[0]

The examples above show:

* Using the Add method to generate multiple records. Here two (2) records were specified.
* Using the Add method to generate multiple records and simultaneously associate them with primary key table records.
* Supplying multiple primary key records to satisfy foreign key relationships across more than one table.
* The use of a composite key, specified in the structure of the Foreign-Primary classes.