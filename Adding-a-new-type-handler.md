Example:

    public class MyClass
    {
        private IDependency dependency;

        public MyClass(IDependency dependency)
        {
            this.dependency = dependency;
        }
    }

    IPopulator populator = StaticPopulatorFactory.CreateMemoryPopulator();

    populator.Extend(typeof(MyClass), type => new MyClass(new Dependency()));

Lambda parameter 'type' here will equal typeof(MyClass).

You can also map an interface to a concrete type using `Extend`, for example:<br/>

`populator.Extend(typeof(IService), type => new Service());`

Or even:<br/>

`populator.Extend(typeof(IService), type => populator.Make<Service>());`

(In this case make sure both populators are the same instance.)