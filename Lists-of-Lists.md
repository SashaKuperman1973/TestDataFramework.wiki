*Basic:*
```
IEnumerable<DeepA> result = StaticPopulatorFactory.CreateMemoryPopulator().Add<DeepA>(3)

    .SelectListSet(deepA => deepA.DeepB.DeepCList, 2)

    .Set(deepCList => deepCList.Set(deepC => deepC.DeepString, "Preset text"))

    .Make();
```
The first line requests a list of three `DeepA` elements.
The second line requests two `DeepCList`s for each of the three `DeepA`s.
The third line manipulates both `DeepCList`s on each of the three `DeepA`s together. Each `DeepString` will be set to "Preset Text".

*Advanced:*
```
IEnumerable<DeepA> result = populator.Add<DeepA>(5)

    .Skip(1).Take(2)
    .SelectListSet(deepA => deepA.DeepB.DeepCList, 8)

    .Set(deepCList => deepCList.Skip(2).Take(2).Set(deepC => deepC.DeepString, "I"))

    .Set(deepCList => deepCList.Skip(4).Take(2).Set(deepC => deepC.DeepString, "II"))

    ).Make();
```
This operates on 2 elements of the initial `DeepA` list, starting from the second index.
Each of the two elements will have a list of 8 `DeepB.DeepCList`s.
Two `DeepCList` elements starting from the third index will have their `DeepString" properties set to "I".
Two `DeepCList` elements starting from the fifth index will have their `DeepString" properties set to "II".
The result is a colleciton of 5 `DeepA` elements. Any properties not explicitly set will have random values.

*More advanced:*
```
IEnumerable<DeepA> result = populator.Add<DeepA>(5)

    .Skip(1).Take(2)

    .SelectListSet(deepA => deepA.DeepB.DeepCList, 8)

    .Set(deepCList => deepCList.Skip(2).Take(2).Set(deepC => deepC.DeepString, "I"))

    .Set(deepCList => deepCList.Skip(4).Take(2).Set(deepC => deepC.DeepString, "II"))

    // Line of interest here
    .Set(deepCList => deepCList.Skip(6).SelectListSet(deepC => deepC.DeepDList, 3)

        .Set(deepDList => deepDList.Skip(2).Set(deepD => deepD.Integer, 7))

    )

    .ParentList
    .ParentList

    .Skip(3).Set(deepA => deepA.DeepB.String, "Some Text");

    .Make();
```
This expression behaves like the previous example up to the outer `Set` call on the line of interest above.

On the outer `Set` call of the line of interest, a list of 2 elements of `deepCList` are selected from index 6 up to the last element at index 7. On that list, the `DeepDList`s on each of the two elements are selected and each set to a size of 3.

The last of 3 `DeepD` elements on each of the two `deepC.DeepDList`s have their `Integer` property set to 7.

Two calls to `ParentList` takes the context back to the 5 element `DeepA` list. The first `ParentList` call would only take you back to the two-element list requested at the initial `Skip..Take` clause. Calling `

**Note**: It is not currently possible to call `SelectListSet` directly on an object created with `SelectListSet` to get a third dimension. You can however call `SelectListSet` within a lambda expression of a `Set` method as shown at the comment "Line of Interest" above.