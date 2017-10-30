Example:

    class MyClass
    {
        private IDependency dependency;

        public MyClass(IDependency dependency)
        {
            this.dependency = dependency;
        }
    }

    IPopulator populator = this.factory.CreateMemoryPopulator();

    populator.Extend(typeof(MyClass), type => new MyClass(new Dependency()));

Lambda parameter 'type' here will equal typeof(MyClass).