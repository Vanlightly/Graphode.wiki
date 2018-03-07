Where Graphode gets interesting is that it will include database accesses (and other resources in the future) into the graphs it generates.

What Graphode cannot do is know how your configuration system works. Which means that people who want to include resource accesses in the graph will need to write some custom code to integrate it into their own system. 

So in order to find out the name of a database that is accessed, Graphode needs to reach into configuration. May be you use local app.configs, or may be you use Consul, or perhaps you have an in-house centralized configuration system, or you use environment variables. Graphode provides rudimentary hooks to plug in your own custom code that knows how to retrieve this data.

### The Hooks - Detectors and Finders
Detectors detect when a method call is a call to an external resource. Currently only databases are supported but soon any type of access will be detectable.
Finders find the name of the resource (database for example) being accessed. If no Finder exists or the Finder fails to find the name then a ResourceAccess node is created with the name Unknown.

### In-Built Detectors and Finders
Currently out-of-the-box Graphode detects database accesses made via ADO.NET and Entity Framework (SQL Server and MySQL).
Graphode has an in-built app.config finder, which searches for connection strings in web.configs and app.configs. It uses simple rules such as: if there is only one connection string for the application then we assume that it is the connection string of the detected database access.

When there are two or more connection strings then it uses a backtracking search. Starting at the detected resource access, for example ExecuteScalar, then it walks IL instructions, exploring outwards looking for the source of the connection string. It performs a depth first search up to a certain distance from the detected resource access until it finds a call to ConfigurationManager.ConnectionsStrings object. 

This IL instruction walking is made possible by an indexing process which creates an index of the left and right sides of all assignments in the application. Each of these is called a Triple:

1. parent method
2. from (right side of assignment)
3. to (left side of assignment)

For example the following code has many assignments:

```csharp
public int DoSomething()
{
  int x = 10;
  int y = 2;
  int result = Multiple(x, y);
  return result;
}

private int Multiply(int a, int b)
{
  return a*b;
}
```

This will generate the following triples:

- parent, from -> to
- DoSomething, 10 -> stack obj x
- DoSomething, 2 -> stack obj y
- DoSomething, return Multiply -> stack obj result
- DoSomething, stack obj x -> arg 1 Multiply
- DoSomething, stack obj y -> arg 2 Multiply
- Multiply, arg 1 -> stack obj
- Multiply, arg 2 -> stack obj
- Multiply, stack obj -> return

Using this index of Triples, Graphode can walk backwards through the assignment graph in IL very fast.

A more concrete example:
```csharp
public interface IMyConfigClass
{
   string OrdersConnectionString { get; }
   string InvoicesConnectionString { get; }
}

public class MyConfigClass : IMyConfigClass
{
   public MyConfigClass()
   {
       OrdersConnectionString = ConfigurationManager.ConnectionStrings["OrdersDb"];
       InvoicesConnectionString = ConfigurationManager.ConnectionStrings["InvoicesDb"];
   }

   public string OrdersConnectionString { get; private set; }
   public string InvoicesConnectionString { get; private set; }
}

public class OrdersRepository : IOrdersRepository
{
   private IMyConfigClass _configuration;

   public OrdersRepository(IMyConfigClass configuration)
   {
      _configuration = configuration;
   }

   public IEnumerable<Order> GetOrders()
   {
       using (var context = new OrdersContext(_configuration.OrdersConnectionString))
       {
           return context.Orders;
       }
   }
}
```
In the above example, to find the correct connection string, the backtracking search must successfully navigate:
- stack obj context.Orders -> return
- revert to owner object (stack obj context)
- OrdersContext.ctor -> stack obj context
- IMyConfigClass.get_OrdersConnectionString() return -> OrdersContext.ctor arg1
- stack obj -> MyConfigClass.get_OrdersConnectionString() return
- MyConfigClass.set_OrdersConnectionString() arg1 -> stack obj
- ConnectionManager.ConnectionStringSettingsCollection::[System.String] -> MyConfigClass.set_OrdersConnectionString() arg1

From the ConnectionManager.ConnectionStringSettingsCollection::[System.String], we can take the string and look for a connection string name with the matching value.

This is still an immature feature and is not always able to successfully find the source of the connection string. It is greatly more complicated than creating the call graph. But the backtracking search is only required when two or more connection strings are candidates.

Sometime in the future this will be improved and documented to make it easier to use when creating custom Finders.