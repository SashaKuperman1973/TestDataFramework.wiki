```
    Subject aSubject = StaticPopulatorFactory.CreateMemoryPopulator()

        .Add<Subject>()

        .SetList(subject => subject.DeepA.DeepBCollection, 10)

        .Set(deepB => deepB.DeepC.AnInteger, 7)

        .Make();
```
DeepB, the element type of DeepBCollection, has a property DeepC, which has a property of AnInteger, which is set.
<br /><br />
Instances of AnInteger for all ten elements of DeepBCollection will be set to 7.<br />
<br />
```
    public class Subject
    {
        public DeepA DeepA { get; set; }

        public string Text { get; set; }
    }

    public class DeepA
    {
        public string TextA { get; set; }

        public List<DeepB> DeepBCollection { get; set; }
    }

    public class DeepB
    {
        public DeepC DeepC { get; set; }

        public DateTime ADateTime { get; set; }
    }

    public class DeepC
    {
        public int AnInteger { get; set; }

        public string ATextProperty { get; set; }
    }
```

