Decorate properties with these attributes for more functionality:

For numeric types:

	public MaxAttribute(long max)
	
	public MinAttribute(long min)
	

For DateTime types:
	
	public MaxAttribute(DateTime max)
	
	public MinAttribute(DateTime min)
	
	public PastOrFutureAttribute(PastOrFuture pastOrFuture)

For string types:

	public StringLengthAttribute(int length)
	
For floating point types:

	public PrecisionAttribute(int precision)
	
Miscellaneous:

	EmailAttribute (parameterless constructor)
	
Primary-Foreign Key and Sql Server (see the related sections for usage):

	// The TableAttribute is used to decorate a class

	public TableAttribute(string catalogueName, string schema, string name)
	public TableAttribute(string schema, string name)
	public TableAttribute(string name)

	// These attributes decorate properties

	PrimaryKeyAttribute

	public ForeignKeyAttribute(Type primaryTableType, string primaryKeyName)
	public ForeignKeyAttribute(string primaryTableName, string primaryKeyName)
	public ForeignKeyAttribute(string schema, string primaryTableName, string primaryKeyName)

	ColumnAttribute	
	
ColumnAttribute just maps a property to an Sql Server column name. Without it the property name is the default column name.

Two table names with the same schema and name but different databases (ie. catalogueName) could cause a collision when attempting to reference it from a ForeignKeyAttribute.

