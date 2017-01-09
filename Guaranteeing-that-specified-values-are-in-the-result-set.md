A basic usage:

GuaranteeByFixedQuantity

	IPopulator populator = this.factory.CreateMemoryPopulator();

	OperableList<int> collectionOfInts = populator.Add<int>(10)

		.GuaranteeByFixedQuantity(new int[]
		{
			111, 222, 333,
		}, 6);

	populator.Bind();

	collectionOfInts.ToList().ForEach(i => Console.WriteLine(i.RecordObject));

Sample output:

	92537962
	333
	1789572397
	831875554
	111
	222
	333
	222
	1213917979
	111

GuaranteeByPercentageOfTotal

	IPopulator populator = this.factory.CreateMemoryPopulator();

	OperableList<int> collectionOfInts = populator.Add<int>(10)

		.GuaranteeByPercentageOfTotal(new int[]
		{
			111, 222, 333,
		}, 30);

	populator.Bind();

	collectionOfInts.ToList().ForEach(i => Console.WriteLine(i.RecordObject));

Sample output:

	2061192071
	569658772
	867716929
	111
	798827600
	333
	1123101382
	1666176275
	1062724035
	222

The GuaranteeByFixedQuantity method above tries to populate at least 6 elements of the result collection with all the values from the collection passed into it.

The GuaranteeByPercentageOfTotal method above tries to populate approximately 30% of the result collection with all the values from the collection passed into it.

An exception will be thrown if all the Guarantee... methods cannot fit their values into the target collection at the requested frequency.

The type of the collection to pass into the GuaranteeByPercentageOfTotal and GuaranteeByFixedQuantity methods is an Object, in order to allow for methods (eg. a lambda method) to be mixed and matched with explicit values. An exception will be thrown if any of the resulting types don't evaluate to the OperableList collection's type.

A more advanced scenario:

	IPopulator populator = this.factory.CreateMemoryPopulator();

	IList<RecordReference<SubjectClass>> subjectReference = populator.Add<SubjectClass>(2);

	OperableList<ForeignSubjectClass> foreignReference =
		populator.Add<ForeignSubjectClass>(20, subjectReference[1])

		.GuaranteeByPercentageOfTotal(new Func<ForeignSubjectClass>[]
		{
                    () => new ForeignSubjectClass {SecondInteger = 777},

                    () => new ForeignSubjectClass 
                          {
                              SecondInteger = subjectReference[1].RecordObject.IntegerWithMax
                          },

                    () => new ForeignSubjectClass {SecondInteger = 999},
		}, 50)

                .GuaranteeByFixedQuantity(new Func<ForeignSubjectClass>[]
                {
                        () => new ForeignSubjectClass {SecondInteger = 111},

                        () => new ForeignSubjectClass 
                              {
                                   SecondInteger = subjectReference[0].RecordObject.IntegerWithMax
                              },

                        () => new ForeignSubjectClass {SecondInteger = 222},
                    }, 5);

	populator.Bind();

	Console.WriteLine("SubjectClass[1].IntegerWithMax: "
		+ subjectReference[1].RecordObject.IntegerWithMax);

	Console.WriteLine("SubjectClass[0].IntegerWithMax: "
		+ subjectReference[0].RecordObject.IntegerWithMax);

	int i = 1;
	foreignReference.ToList().ForEach(r => 
		Console.WriteLine(i++ + ".\r\n" + r.RecordObject.ToString()));

Note that referential integrity will be enforced on the foreign reference even though the object initializer does not consider the foreign key properties.

Here is a sample output of the above code:

	SubjectClass[1].IntegerWithMax: 5
	SubjectClass[0].IntegerWithMax: 18
	1.
	Key 			1
	ForeignIntKey 	2
	ForeignGuidKey 	32155ad7-5f0a-4913-bebe-ca6c7ad5295f
	SecondInteger 	18

	2.
	Key 			19
	ForeignIntKey 	2
	ForeignGuidKey 	32155ad7-5f0a-4913-bebe-ca6c7ad5295f
	SecondInteger 	999

	3.
	Key 			14
	ForeignIntKey 	2
	ForeignGuidKey 	32155ad7-5f0a-4913-bebe-ca6c7ad5295f
	SecondInteger 	777

	4.
	Key 			4
	ForeignIntKey 	2
	ForeignGuidKey 	32155ad7-5f0a-4913-bebe-ca6c7ad5295f
	SecondInteger 	222

	5.
	Key 			5
	ForeignIntKey 	2
	ForeignGuidKey 	32155ad7-5f0a-4913-bebe-ca6c7ad5295f
	SecondInteger 	1447156515

	6.
	Key 			6
	ForeignIntKey 	2
	ForeignGuidKey 	32155ad7-5f0a-4913-bebe-ca6c7ad5295f
	SecondInteger 	5

	7.
	Key 			13
	ForeignIntKey 	2
	ForeignGuidKey 	32155ad7-5f0a-4913-bebe-ca6c7ad5295f
	SecondInteger 	111

	8.
	Key 			14
	ForeignIntKey 	2
	ForeignGuidKey 	32155ad7-5f0a-4913-bebe-ca6c7ad5295f
	SecondInteger 	777

	9.
	Key 			19
	ForeignIntKey 	2
	ForeignGuidKey 	32155ad7-5f0a-4913-bebe-ca6c7ad5295f
	SecondInteger 	999

	10.
	Key 			10
	ForeignIntKey 	2
	ForeignGuidKey 	32155ad7-5f0a-4913-bebe-ca6c7ad5295f
	SecondInteger 	1952091344

	11.
	Key 			11
	ForeignIntKey 	2
	ForeignGuidKey 	32155ad7-5f0a-4913-bebe-ca6c7ad5295f
	SecondInteger 	5

	12.
	Key 			14
	ForeignIntKey 	2
	ForeignGuidKey 	32155ad7-5f0a-4913-bebe-ca6c7ad5295f
	SecondInteger 	777

	13.
	Key 			13
	ForeignIntKey 	2
	ForeignGuidKey 	32155ad7-5f0a-4913-bebe-ca6c7ad5295f
	SecondInteger 	111

	14.
	Key 			14
	ForeignIntKey 	2
	ForeignGuidKey 	32155ad7-5f0a-4913-bebe-ca6c7ad5295f
	SecondInteger 	777

	15.
	Key 			15
	ForeignIntKey 	2
	ForeignGuidKey 	32155ad7-5f0a-4913-bebe-ca6c7ad5295f
	SecondInteger 	5

	16.
	Key 			16
	ForeignIntKey 	2
	ForeignGuidKey 	32155ad7-5f0a-4913-bebe-ca6c7ad5295f
	SecondInteger 	18

	17.
	Key 			17
	ForeignIntKey 	2
	ForeignGuidKey 	32155ad7-5f0a-4913-bebe-ca6c7ad5295f
	SecondInteger 	1251803996

	18.
	Key 			18
	ForeignIntKey 	2
	ForeignGuidKey 	32155ad7-5f0a-4913-bebe-ca6c7ad5295f
	SecondInteger 	1897939560

	19.
	Key 			19
	ForeignIntKey 	2
	ForeignGuidKey 	32155ad7-5f0a-4913-bebe-ca6c7ad5295f
	SecondInteger 	999

	20.
	Key 			20
	ForeignIntKey 	2
	ForeignGuidKey 	32155ad7-5f0a-4913-bebe-ca6c7ad5295f
	SecondInteger 	108907380

