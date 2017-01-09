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