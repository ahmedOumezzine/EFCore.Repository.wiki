# ⚙️ Configuration et Enregistrement des Services

Cette page explique comment configurer et enregistrer le `Generic Repository` dans une application .NET via l'**injection de dépendances (DI)**.

Le repository est conçu pour fonctionner avec **EF Core** et s'intègre parfaitement avec **ASP.NET Core**, **minimal APIs**, et les applications console.

---

## 🔧 Méthode : `AddGenericRepository<TDbContext>`

Enregistre les services du repository générique dans le conteneur d’injection de dépendances.

### 🔹 Paramètres

| Paramètre | Description |
|-----------|-------------|
| `TDbContext` | Le type de votre `DbContext` EF Core (ex: `AppDbContext`). |
| `services` | L'instance de `IServiceCollection` à étendre. |
| `lifetime` | Durée de vie du service (`Scoped`, `Singleton`, `Transient`). Par défaut : `ServiceLifetime.Scoped`. |

### 🔹 Retourne
- `IServiceCollection` : Pour permettre le chaînage.

### 🔹 Exceptions
| Exception | Condition |
|-----------|-----------|
| `ArgumentNullException` | Lancée si `services` est `null`. |

---

## 🚀 Exemples d'Utilisation

### 1. ASP.NET Core (Startup.cs)
```csharp
	public class Startup
	{
		public void ConfigureServices(IServiceCollection services)
		{
			// 🔹 Configuration du DbContext
				services.AddDbContext<AppDbContext>(options =>
				options.UseSqlServer(Configuration.GetConnectionString("DefaultConnection")));
			// 🔹 Ajout du Generic Repository
			services.AddGenericRepository<AppDbContext>();
			// 🔹 Autres services
			services.AddControllers();
			services.AddSwaggerGen();
		}
	}```
 
### 2. Minimal API (.NET 6+)
	var builder = WebApplication.CreateBuilder(args);

	// 🔹 Ajout du DbContext
	builder.Services.AddDbContext<AppDbContext>(options =>
		options.UseSqlServer(builder.Configuration.GetConnectionString("DefaultConnection")));

	// 🔹 Ajout du Generic Repository
	builder.Services.AddGenericRepository<AppDbContext>();

	// 🔹 Autres services
	builder.Services.AddEndpointsApiExplorer();
	builder.Services.AddSwaggerGen();

	var app = builder.Build();

	// 🔹 Routes
	app.MapGet("/products", async (IRepository repo) =>
	{
		return await repo.GetListAsync<Product>();
	});

	app.Run();

### 3. Avec durée de vie personnalisée
	// 🔹 Exemple : Transient (rare, mais possible)
	services.AddGenericRepository<AppDbContext>(ServiceLifetime.Transient);
	
	// 🔹 Ou Singleton (déconseillé pour DbContext)
	services.AddGenericRepository<AppDbContext>(ServiceLifetime.Singleton);

> ⚠️ Recommandation : Utilise Scoped (par défaut) pour les opérations unit-of-work.


### 4. Injection dans un contrôleur
	[ApiController]
	[Route("api/[controller]")]
	public class ProductsController : ControllerBase
	{
    private readonly IRepository _repository;
	
    public ProductsController(IRepository repository)
    {
        _repository = repository;
    }

    [HttpGet]
    public async Task<IActionResult> Get()
    {
        var products = await _repository.GetListAsync<Product>();
        return Ok(products);
    }

    [HttpPost]
    public async Task<IActionResult> Create(Product product)
    {
        await _repository.AddAndSaveAsync(product);
        return CreatedAtAction(nameof(Get), new { id = product.Id }, product);
    }
}

### 📌 Bonnes pratiques
|Recommandation   | Explication  |
| ------------ | ------------ |
| ✅ Utilise AddGenericRepository<TDbContext>() après AddDbContext  |  	L'ordre est important pour que le repository ait accès au DbContext. |
|✅ Garde ServiceLifetime.Scoped	   | Correspond au cycle de vie d'une requête HTTP.  |
| ❌ Évite Singleton pour les repositories	  | Risque de fuites de mémoire ou d'état partagé.  |
| ✅ Utilise des IRepository spécifiques si nécessaire  | Pour des méthodes métier complexes.  |
 