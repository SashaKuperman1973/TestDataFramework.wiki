### A simple example
*A primary key table and a foreign key table:*
```
	[Table("MyCatalogue", "dbo", "Primary")]
	public class PrimaryKeyTable
	{
	  [PrimaryKey]
	  public string PrimaryKey { get; set; }

	  public int SomeData { get; set; }
	}
	

	[Table("Foreign")]
	public class ForeignKeyTable
	{
	  [ForeignKey(typeof(PrimaryKeyTable), nameof(PrimaryKeyTable.PrimaryKey))]
	  public string ForeignKey { get; set; }

	  public int SomeData { get; set; }
	}
```

*Use the Sql Client Popualtor:*
```
	IPopulator populator = StaticPopulatorFactory.CreateSqlClientPopulator(
		@"Data Source=.\SqlExpress;Initial Catalog=TestDataFramework;
                  Integrated Security=SSPI;");

	var primaryRecordReference = populator.Add<PrimaryKeyTable>();

	var foreignRecordReferences = populator.Add<ForeignKeyTable>(2,
                                                      primaryRecordReference);
	
        using (var transactionScope =
          new TransactionScope(TransactionScopeOption.Required,
              new TransactionOptions {IsolationLevel = IsolationLevel.ReadCommitted}))
          {
              populator.Bind();

              // Typical use case: don't commit the transaction. 
              // So no transactionScope.Complete() statement.

              {Call tests that consume DB data within the 
              transaction scope if you don't want it to be committed}
          }
```
**IMPORTANT**: Primary/foreign relationships must be made by including primary key table reference(s) in the Add<T>() overloads or with calls to the RecordReference.AddPrimaryRecordReference method, if there are any such constraints in the target database. This is so the randomization algorithm can generate corresponding values and not break referential integrity.

See the section on programmatic attributes to keep the attribute declarations out of your models if you want.

The Table, PrimaryKey and ForeignKey attributes work with Sql Server databases. The attributes are respected by the in-memory only populator also.
Without the TableAttribute, the name of the class acts as the table name by default.

TableAttribute constructor overloads:
```
public TableAttribute(string catalogueName, string schema, string name)  
public TableAttribute(string schema, string name)  
public TableAttribute(string name)  
```
ForeignKeyAttribute constructor overloads:
```
public ForeignKeyAttribute(Type primaryTableType, string primaryKeyName)  
public ForeignKeyAttribute(string primaryTableName, string primaryKeyName)  
public ForeignKeyAttribute(string schema, string primaryTableName, string primaryKeyName)  
```
PrimaryKeyAttribute constructor:
```
public PrimaryKeyAttribute(KeyTypeEnum keyType = KeyTypeEnum.Manual)  
```
The KeyTypeEnum:
```
public enum KeyTypeEnum
{
	Auto,
	Manual,
	None,
}
```
Auto means that the related primary key column in the database table is an auto-incremented identity with the primary key column value assigned by SQL Server.

Manual does not mean that you have to assign to the column yourself, it means that this tool will assign a value for it and that the column in the database is not an auto-incremented identity.

None means no value is assigned by the tool.

Auto and Manual primary keys can be any of the integral numeric types (not floating point) and strings.
