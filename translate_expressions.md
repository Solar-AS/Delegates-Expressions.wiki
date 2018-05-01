## Expression Translations

One of the most commons use cases for the existence of expressions is their ability to be translated into other languages. Thus, the same query language (LINQ) can be used to query disparate query sources: _SQL Server_ (prior translation of the expression into SQL), _MongoDb_ (translating them into the Mongo query language), _LDAP_ (prior translation of the expression to LDAP syntax), and so forth.

```csharp
void Main()
{
	IMongoQueryable<Entity> query = new MongoClient()
			.GetDatabase("test")
			.GetCollection<Entity>("test")
			.AsQueryable();
			
	Expression<Func<Entity, bool>> greatherThanTwo = i => i.Id > 2;
	
	query.Where(greatherThanTwo.Dump("Expression", 1))
		.ToString().Dump("Query");
}

// Define other methods and classes here
public class Entity
{
	public long Id { get; set; }
}
```