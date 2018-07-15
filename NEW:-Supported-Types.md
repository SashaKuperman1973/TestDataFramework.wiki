Currently the primitive types are supported (including nullables), plus strings, DateTimes and Guids. Also, an attempt will be made to populate complex types. The constructor with the least number of parameters will be chosen.

There are a couple of known types that the system will attempt to populate:

KeyValuePair, IDictionary, Dictionary, IEnumerable, List, IList

Arrays are supported:
```
    public class SubjectClass
    {
        public int[,,] MultiDimensionalArray { get; set; }

        public int[][][] JaggedArray { get; set; }

        public int[,,][][,] MultiDimensionalJaggedArray { get; set; }

        public int[][,,][] JaggedMultiDimensionalArray { get; set; }
    }
```

Complex types don't make sense for Sql Server database population and won't work with it since the related handlers are not written.
