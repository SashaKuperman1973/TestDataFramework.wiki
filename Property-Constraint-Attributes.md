For numeric types:

	public MaxAttribute(long max)
	
	public MinAttribute(long max)
	

For DateTime types:
	
	public MaxAttribute(DateTime max)
	
	public MinAttribute(DateTime max)
	
	public PastOrFutureAttribute(PastOrFuture pastOrFuture)

For string types:

	public StringLengthAttribute(int length)
	
For floating point types:

	public PrecisionAttribute(int precision)
	
Miscellaneous:

	EmailAttribute (parameterless constructor)
	
Primary-Foreign Key and Sql Server (see the related sections for usage):

	PrimaryKeyAttribute
	ForeignKeyAttribute
	TableAttribute
	ColumnAttribute	
	
ColumnAttribute just maps a property to an Sql Server column name. Without it the property name is the default column name.

