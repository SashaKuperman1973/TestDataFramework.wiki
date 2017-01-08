Currently the primitive types are supported (including nullables), plus strings, DateTimes and Guids. Also, an attempt will be made to populate complex types, if they have a parameterless constructor. This is in line with the idea of populating DTOs.

In addition, there are a couple of known types that the system will attempt to populate:

KeyValuePair, IDictionary, Dictionary, IEnumerable, List, IList

Arrays are supported:

    public class SubjectClass
    {
        public int[,,] MultiDimensionalArray { get; set; }

        public int[][][] JaggedArray { get; set; }

        public int[,,][][,] MultiDimensionalJaggedArray { get; set; }

        public int[][,,][] JaggedMultiDimensionalArray { get; set; }
    }

Obviously, the complex types don't make sense for Sql Server database population and won't work with it since the related handlers are not written.

