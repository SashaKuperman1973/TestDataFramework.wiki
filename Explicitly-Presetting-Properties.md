Basic Usage:

	using TestDataFramework.Factories;
	using TestDataFramework.Populator.Concrete;
	using TestDataFramework.Populator.Interfaces;

	...

	IPopulator populator = StaticPopulatorFactory.CreateMemoryPopulator();

	RecordReference<SubjectClass> reference = populator.Add<SubjectClass>()

	reference
		.Set(obj => obj.AnInteger, 5);
		.Set(obj => obj.AString, "Hello");