Your entities can now be POCOs using programmatic assignment of "virtual" attributes to your classes and properties. 

Attributes that are assigned programmatically are treated by this framework as if they were actually decorated on classes and properties. Note that this only applies to attribute types that are part of this tool. You can't just declare an unrelated attribute programatically with this product and have it recognized in a different code base.

You can also mix and match programmatic attributes and declarative attributes (though I don't know why you would want to, this is a consequence of the design).

I am also bundling a GUI tool that I derived from an SQL script I found online to generate code from database tables. I'm putting the executable in the nuget package folder for this project. The source code is at https://github.com/SashaKuperman1973/TestDataCodeGenerator.

Here is a comparison of the Declarative mode output and the POCO mode output of the GUI tool. The POCO mode output also serves as an example of how to manually code programmatic attribute assignments:

DECLARATIVE

ManualKeyPrimaryTable.cs:


`test;`
`test;`
