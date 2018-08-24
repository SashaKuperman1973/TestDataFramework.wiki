*Basics:*
```
Subject subject = StaticPopulatorFactory.CreateMemoryPopulator()

    .Add<Subject>()

    .SetList(s => s.DeepA.StringCollection, 25)

    .Skip(2).Take(10).GuaranteeByPercentageOfTotal(new[] { "Hello", "Goodbye" }, 20)

    .ParentList

    .Skip(12).Take(8).GuaranteeByFixedQuantity(new[] { "Greetings", "Fairwell" }, 3)

    .Make();
```
`StringCollection` will consist of 25 elements. 

The first `Skip...Take` clause will result in a sublist. 

The `ParentList` property will return the list present after the `SetList` call again. Both `Skip...Take` clauses operate on the same initial list instance in this case. They must share the available elements in `StringCollection`.

Five instances of "Hello" and "Goodbye" will be distributed randomly in the `StringCollection` from index 2 to index 11, each string appearing at least once.

Three instances of "Greetings" and "Fairwell" will be distributed randomly from index 12 to index 19, each string appearing at least once.

*ParentList, RootList and Root:*
```
Subject subject = StaticPopulatorFactory.CreateMemoryPopulator()

    .Add<Subject>()

    .SetList(s => s.DeepA.StringCollection, 30)

    .Skip(2).Take(10).GuaranteeByPercentageOfTotal(new[] {"Hello", "Goodbye"}, 60)

        .Skip(2).Take(3).GuaranteeByFixedQuantity(new[] {"Greetings", "Fairwell"})

                
    .ParentList

                
    .Skip(4).GuaranteeByFixedQuantity(new [] {"One", "Two"})

                
    .RootList

                
    .Skip(20).Take(5).GuaranteeByFixedQuantity(new [] {"Last", "Show", "Today"})

                
    .Root
                
                
    .Set(m => m.DeepA.TextA, "Sample Text")

    .Make();
```
`StringCollection` will consist of 30 elements.

The first list resulting from the first `Skip...Take` is a sublist of StringCollection and its size is 10 elements. It starts at index 2. "Hello" and "Goodbye" are its required element values.

The second list, whose required values are "Greetings" and "Fairwell", is a sublist of the "Hello/Goodbye" list. The context of the `Skip...Take` for this sublist is the range of the previous list (10 elements, starting at index 2 of `StringCollection`). 
Relative to the `StringCollection`, this sublist starts at index 4 and has a size of 3, because the `Take` has an argument of "3".

There must be enough space for 3 elements for the subset within the parent set combined with 6 elements in the parent set for its own guaranteed values.

Next `ParentList` is called.

It gets the parent list of the "Greetings/Fairwell" list, which is the "Hello/Goodbye" list.
A sublist is requested off of the "Hello/Goodbye" list with required values {"One", "Two"}. It skips 4 first. It's range, relative to `StringCollection` starts at index 6 (because "Hello/Goodbye" list skips 2 first) and has a size of 6 elements (the remainder of the 10 elements of the parent list after skipping 4).

Then `RootList` is called. This brings the context back to the `StringCollection` list. A `GuaranteeByFixedQuantity` operation from index 20 with size 5 is requested at this point.

After that, `Root` is called. The result of this property is the original reference to the Subject object being worked on in this chain of commands. Here, for illustration, `Subject.DeepA.TextA` property is explicitly set.