Basic Usage:

	using TestDataFramework.Factories;
	using TestDataFramework.Populator.Concrete;
	using TestDataFramework.Populator.Interfaces;

	...

	IPopulator populator = StaticPopulatorFactory.CreateMemoryPopulator();

	RecordReference<SubjectClass> reference = populator.Add<SubjectClass>()

	reference
		.Set(obj => obj.AnInteger, 5)
		.Set(obj => obj.AString, "Hello");

The value input to Set can be a method (eg. a lambda method) as well. This is useful if you want previously populated values used later. Objects are populated in the order that their Add statements occur. So you can do this:

	RecordReference<SubjectClassA> referenceA = populator.Add<SubjectClassA>()
	RecordReference<SubjectClassB> referenceB = populator.Add<SubjectClassB>()

	referenceB.Set(obj.AnotherInteger, () => referenceA.AnInteger);

	...

	populator.Bind()

	// Remember that the RecordObject property off of RecordReference
	// holds the randomized output object.

	// After the call to Bind, referenceB.RecordObject.AnotherInteger will be 
	// set to the randomized value of referenceA.RecordObject.AnInteger
