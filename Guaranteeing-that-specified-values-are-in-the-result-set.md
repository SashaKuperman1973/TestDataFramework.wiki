Usage:

	IPopulator populator = this.factory.CreateMemoryPopulator();

	IList<RecordReference<SubjectClass>> subjectReference = populator.Add<SubjectClass>(2);

	OperableList<ForeignSubjectClass> foreignReference =
		populator.Add<ForeignSubjectClass>(20, subjectReference[1])

			.GuaranteeByPercentageOfTotal(new object[]
			{
				new ForeignSubjectClass {SecondInteger = 777},

				(Func<ForeignSubjectClass>)
				(() => new ForeignSubjectClass {
					SecondInteger = subjectReference[1].RecordObject.IntegerWithMax
				}),

				new ForeignSubjectClass {SecondInteger = 999},
			}, 50)

			.GuaranteeByFixedQuantity(new object[]
			{
				new ForeignSubjectClass {SecondInteger = 111},

				(Func<ForeignSubjectClass>)
				(() => new ForeignSubjectClass {
					SecondInteger = subjectReference[0].RecordObject.IntegerWithMax
				}),

				new ForeignSubjectClass {SecondInteger = 222},
			}, 5);

	populator.Bind();

	Console.WriteLine("SubjectClass[1].IntegerWithMax: " + subjectReference[1].RecordObject.IntegerWithMax);
	Console.WriteLine("SubjectClass[0].IntegerWithMax: " + subjectReference[0].RecordObject.IntegerWithMax);
	int i = 1;
	foreignReference.ToList().ForEach(r => Console.WriteLine(i++ + ".\r\n" + r.RecordObject.ToString()));


Note that referential integrity will be enforced on the foreign reference even though the object initializer does not consider the foreign key properties.

The GuaranteeByPercentageOfTotal method above tries to populate at least 50% of the result collection with all the values from the collection passed into GuaranteeByPercentageOfTotal.

The GuaranteeByFixedQuantity method above tries to populate at least 5 elements of the result collection with all the values from the collection passed into GuaranteeByFixedQuantity.

An exception will be thrown if all the Guarantee... methods cannot fit at least each of their values once into the target OperableList.

The type of the collection to pass into the GuaranteeByPercentageOfTotal and GuaranteeByFixedQuantity methods is an Object, in order to allow for methods to be mixed and matched with explicit values. An exception will be thrown if any of the resulting types don't evaluate to the OperableList collection type.