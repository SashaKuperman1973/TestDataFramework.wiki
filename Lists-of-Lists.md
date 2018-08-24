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

```
*More advanced:*
IEnumerable<DeepA> result = populator.Add<DeepA>(5)

    .Skip(1).Take(2)
    .SelectListSet(deepA => deepA.DeepB.DeepCList, 7)

    .Set(deepCList => deepCList.Skip(2).Take(2).Set(deepC => deepC.DeepString, "I"))

    .Set(deepCList => deepCList.Skip(4).Take(2).Set(deepC => deepC.DeepString, "II"))

    .Set(deepCList => deepCList.Skip(6).SelectListSet(deepC => deepC.DeepDList, 3)
        .Set(deepDList => deepDList.Skip(2).Set(deepD => deepD.Integer, 7))

    ).Make();
```
This expression behaves like the previous example up to the last outer `Set` call. 