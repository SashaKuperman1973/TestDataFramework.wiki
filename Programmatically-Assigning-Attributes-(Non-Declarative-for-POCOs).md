Your entities can now be POCOs using programmatic assignment of "virtual" attributes to your classes and properties. 

Attributes that are assigned programmatically are treated by this framework as if they were actually decorated on classes and properties. Note that this only applies to attribute types that are part of this tool. You can't just declare an unrelated attribute programatically with this product and have it recognized in a different code base.

You can also mix and match programmatic attributes and declarative attributes (though I don't know why you would want to, this is a consequence of the design).

I am also bundling a GUI tool that I derived from an SQL script I found online to generate code from database tables. I'm putting the executable in the nuget package folder for this project. The source code is available at https://github.com/SashaKuperman1973/TestDataCodeGenerator.

Here is a comparison of the Declarative mode output and the POCO mode output of the GUI tool. The POCO mode output also serves as an example of how to manually code programmatic attribute assignments:

DECLARATIVE

ManualKeyPrimaryTable.cs:

	using System;
	using TestDataFramework;

	namespace Ding
	{
	  [Table("TestDataFramework", "dbo", "ManualKeyPrimaryTable")]
	  public class ManualKeyPrimaryTable
	  {
		[StringLength(20)]
		[PrimaryKey(PrimaryKeyAttribute.KeyTypeEnum.Manual)]
		public string Key1 { get; set; }

		[PrimaryKey(PrimaryKeyAttribute.KeyTypeEnum.Manual)]
		public int Key2 { get; set; }

		[StringLength(50)]
		public string AString { get; set; }

		[Precision(2)]
		public decimal ADecimal { get; set; }

		[Precision(3)]
		public decimal AFloat { get; set; }

	  }
	}

ManualKeyForeignTable.cs:

	using System;
	using TestDataFramework;

	namespace Dong
	{
	  [Table("TestDataFramework", "dbo", "ManualKeyForeignTable")]
	  public class ManualKeyForeignTable
	  {
		[PrimaryKey(PrimaryKeyAttribute.KeyTypeEnum.Manual)]
		public Guid UserId { get; set; }

		[StringLength(20)]
		[ForeignKey("dbo", "ManualKeyPrimaryTable", "Key1")]
		[PrimaryKey(PrimaryKeyAttribute.KeyTypeEnum.Manual)]
		public string ForeignKey1 { get; set; }

		[ForeignKey("dbo", "ManualKeyPrimaryTable", "Key2")]
		public int ForeignKey2 { get; set; }

		public short AShort { get; set; }

		public long ALong { get; set; }

	  }
	}

PROGRAMMATIC (POCO)

ManualKeyPrimaryTable.cs:

	using System;
	using TestDataFramework;

	namespace Ding
	{
	  public class ManualKeyPrimaryTable
	  {
		public string Key1 { get; set; }

		public int Key2 { get; set; }

		public string AString { get; set; }

		public decimal ADecimal { get; set; }

		public decimal AFloat { get; set; }

	  }
	}

ManualKeyForeignTable.cs:

	using System;
	using TestDataFramework;

	namespace Dong
	{
	  public class ManualKeyForeignTable
	  {
		public Guid UserId { get; set; }

		public string ForeignKey1 { get; set; }

		public int ForeignKey2 { get; set; }

		public short AShort { get; set; }

		public long ALong { get; set; }

	  }
	}

Decorator.cs:

	using System;
	using TestDataFramework;
	using TestDataFramework.Populator.Interfaces;
	using Ding;
	using Dong;

	namespace TestModel
	{
		public class Decorator
		{
		  public static void Decorate(IPopulator populator)
		  {

			 populator.DecorateType<ManualKeyPrimaryTable>()

			   .AddAttributeToType(new TableAttribute("TestDataFramework", "dbo",
				"ManualKeyPrimaryTable"))

			   .AddAttributeToMember(m => m.Key1, new StringLengthAttribute(20))

			   .AddAttributeToMember(m => m.Key1, new
					PrimaryKeyAttribute(PrimaryKeyAttribute.KeyTypeEnum.Manual))
					
			   .AddAttributeToMember(m => m.Key2, new
					PrimaryKeyAttribute(PrimaryKeyAttribute.KeyTypeEnum.Manual))
			   
			   .AddAttributeToMember(m => m.AString, new StringLengthAttribute(50))
			   .AddAttributeToMember(m => m.ADecimal, new PrecisionAttribute(2))
			   .AddAttributeToMember(m => m.AFloat, new PrecisionAttribute(3));

			 populator.DecorateType<ManualKeyForeignTable>()

			   .AddAttributeToType(new TableAttribute("TestDataFramework", "dbo",
					"ManualKeyForeignTable"))

			   .AddAttributeToMember(m => m.UserId, new
					PrimaryKeyAttribute(PrimaryKeyAttribute.KeyTypeEnum.Manual))
					
			   .AddAttributeToMember(m => m.ForeignKey1, new StringLengthAttribute(20))
			   
			   .AddAttributeToMember(m => m.ForeignKey1, new ForeignKeyAttribute("dbo", 
					"ManualKeyPrimaryTable", "Key1"))
			   
			   .AddAttributeToMember(m => m.ForeignKey1, new
					PrimaryKeyAttribute(PrimaryKeyAttribute.KeyTypeEnum.Manual))
			   
			   .AddAttributeToMember(m => m.ForeignKey2, new ForeignKeyAttribute("dbo",
					"ManualKeyPrimaryTable", "Key2"));
			}
		}
	}

Note that the arguments to the TableAttribute constructor are catalogue (database name), schema and table name. There are overloads with fewer parameters. Also note that adding a TableAttribute is optional. If omitted the table name will be the name of the class and a default schema may be in effect. The default schema is "dbo" for the Sql Server populator. It can be changed.

To be clear, the programmatic population code of which the above is an example is generated by the GUI tool when choosing the POCO option, along with the target classes as well. (I've edited the spacing of the examples to fit better here but the semantics and order of statements/calls is exactly the same).

Since the generator only has database schema information with which to decorate the target classes, generated Foreign Key attributes won't specify Primary Key classes via strong typing. That means that the primary/foreign class matching routine does its best with what it has.

For example, a class with a TableAttribute takes precedence over a class with the same name but no TableAttribute, when searching for a matching primary key class. Here the idea is that something explicitly decorated is considered to be more likely intended to be used with this software.

Note that it is possible to specify primary key classes in a strongly typed manner with the typeof operator when manually using the ForeignKeyAttribute with the appropriate constructor overload.

See the source code for the details of the matching algorithm.