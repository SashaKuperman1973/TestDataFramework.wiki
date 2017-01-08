Your entities can now be POCOs using programmatic assignment of "virtual" attributes to your classes and properties. 

Attributes that are assigned programmatically are treated by this framework as if they were actually decorated on classes and properties. Note that this only applies to attribute types that are part of this tool. You can't just declare an unrelated attribute programatically with this product and have it recognized in a different code base.

You can also mix and match programmatic attributes and declarative attributes (though I don't know why you would want to, this is a consequence of the design).

I am also bundling a GUI tool that I derived from an SQL script I found online to generate code from database tables. I'm putting the executable in the nuget package folder for this project. The source code is at https://github.com/SashaKuperman1973/TestDataCodeGenerator.

Here is a comparison of the Declarative mode output and the POCO mode output of the GUI tool. The POCO mode output also serves as an example of how to manually code programmatic attribute assignments.

DECLARATIVE

ManualKeyPrimaryTable.cs:

  ``using System;
  ``using TestDataFramework;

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
        .AddAttributeToType(new TableAttribute("TestDataFramework", "dbo", "ManualKeyPrimaryTable"))
          .AddAttributeToMember(m => m.Key1, new StringLengthAttribute(20))
          .AddAttributeToMember(m => m.Key1, new PrimaryKeyAttribute(PrimaryKeyAttribute.KeyTypeEnum.Manual))
          .AddAttributeToMember(m => m.Key2, new PrimaryKeyAttribute(PrimaryKeyAttribute.KeyTypeEnum.Manual))
          .AddAttributeToMember(m => m.AString, new StringLengthAttribute(50))
          .AddAttributeToMember(m => m.ADecimal, new PrecisionAttribute(2))
          .AddAttributeToMember(m => m.AFloat, new PrecisionAttribute(3));

        populator.DecorateType<ManualKeyForeignTable>()
        .AddAttributeToType(new TableAttribute("TestDataFramework", "dbo", "ManualKeyForeignTable"))
          .AddAttributeToMember(m => m.UserId, new PrimaryKeyAttribute(PrimaryKeyAttribute.KeyTypeEnum.Manual))
          .AddAttributeToMember(m => m.ForeignKey1, new StringLengthAttribute(20))
          .AddAttributeToMember(m => m.ForeignKey1, new ForeignKeyAttribute("dbo", "ManualKeyPrimaryTable", "Key1"))
          .AddAttributeToMember(m => m.ForeignKey1, new PrimaryKeyAttribute(PrimaryKeyAttribute.KeyTypeEnum.Manual))
          .AddAttributeToMember(m => m.ForeignKey2, new ForeignKeyAttribute("dbo", "ManualKeyPrimaryTable", "Key2"));
      }
    }
  }