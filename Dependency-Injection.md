Dependency Injection, DI for short, is a procedure that provides different dependencies in objects and manages their lifetime. 

As DI Framework AutoFack is used which replaces the internal Net.Core DI Framework.

To make the manual registration of each component as easy as possible, an attribute is created for each component. 
`[Injectable(typeof(FacadeType),InjectableAttribute.LifeTimeType.Hierarchical)]`
This attribute allows you to provide interfaces to objects, objects to objects, or objects as insertable components. 
The attribute also allows you to specify different lifetimes for the objects created. The "LifeTimeType" specifies the lifetime in the attribute.

* **Hierarchical** - A new instance is created for each API controller call.
* **Container** - A single object will be created which will last the whole lifetime of the program => Single tone 