Entity components are used in Subterran to attach behavior or data to entities. These components are generally the easiest and best way to add behavior in your game. Toolbox contains a set of pre-made components for you to use.

## Creating
To create your own entity component you need to create a new class that extends EntityComponent. This base class contains some functionality to simplify communicating with your game world.

```C#
public class MyComponent : EntityComponent
{
}
```

## Initializing
When initializing your component there are two places to put your initialization logic.

**The constructor** is where you need to put default values for properties and receive any dependencies. Dependencies should be received through the constructor's parameters to allow any service locators to inject them.

**Initialize() implementing IInitializable** is where you need to put actual initialization logic. Here the `Entity` property in `EntityComponent` will be available to your component. This will be called at the start of engine Update if your component is not yet initialized.

```C#
public class MyComponent : EntityComponent, IInitializable
{
	private readonly MyDependency _dependency;

	public MyComponent(MyDependency dependency)
	{
		_dependency = dependency;
	}

	public float SomeProperty { get; set; }

	public void Initialize()
	{
		_dependency.DoSomething(SomeProperty);
	}
}
```