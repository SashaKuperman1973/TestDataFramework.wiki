Usage:

	using TestDataFramework.Factories;
	using TestDataFramework.Populator.Concrete;
	using TestDataFramework.Populator.Interfaces;

	...

	IPopulator populator = StaticPopulatorFactory.CreateMemoryPopulator();

	RecordReference<SubjectClass> reference = populator.Add<SubjectClass>()

	reference
	    .SetRange(obj => obj.AnInteger, new int[] {2, 4, 6, 8})
	    .SetRange(obj => obj.AString, new string[] {"Yes", "No", "Maybe");

	...

	populator.Bind()

A method (eg. a lambda method) can be used in place of the collection value input above. This has the same advantages as documented in [Explicitly Presetting Properties](Explicitly-Presetting-Properties), namely that you can use the result random values from previous Add() statements in the current call to SetRange().