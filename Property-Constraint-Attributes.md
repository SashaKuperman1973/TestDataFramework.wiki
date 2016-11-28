For numeric types:

	MaxAttribute:
	
	public MaxAttribute(long max)
	
	MinAttribute:
	
	public MinAttribute(long max)
	

For DateTime types:
	
	MaxAttribute:
	
	public MaxAttribute(DateTime max)
	
	MinAttribute:
	
	public MinAttribute(DateTime max)
	
	PastOrFutureAttribute :
	
	public PastOrFutureAttribute(PastOrFuture pastOrFuture)

For string types:

	StringLengthAttribute:
	
	public StringLengthAttribute(int length)
	
For floating point types:

	PrecisionAttribute:
	
	public PrecisionAttribute(int precision)
	
Miscellaneous:

	EmailAttribute (parameterless constructor)
	
Primary-Foreign Key and Sql Server (see the related sections for usage):

	PrimaryKeyAttribute
	ForeignKeyAttribute
	TableAttribute
	ColumnAttribute	
	
ColumnAttribute just maps a property to an Sql Server column name. Without it the property name is the default column name.

