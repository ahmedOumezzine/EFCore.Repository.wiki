# Méthodes de Récupération d'Entités dans le Repository

Ce repository fournit un ensemble de méthodes pour **récupérer des entités** à partir de la base de données, en tenant compte du **soft delete**. Toutes les méthodes excluent automatiquement les entités marquées comme supprimées (`IsDeleted = true`) par défaut, sauf indication contraire. Ces méthodes sont conçues pour récupérer des entités par clé primaire, avec des options pour inclure des relations, désactiver le suivi, ou projeter des propriétés spécifiques.

> ⚠️ **Soft Delete pris en compte**  
> Toutes les méthodes de récupération excluent automatiquement les entités marquées comme supprimées, garantissant que seules les entités actives sont retournées.

---

## 🧩 Méthodes de Récupération

### 1. `GetByIdAsync<TEntity>(Guid? id, CancellationToken cancellationToken = default)`

Récupère une entité par son identifiant `Guid`.

**Paramètres :**

| Paramètre          | Description                                      |
|--------------------|--------------------------------------------------|
| `id`               | L'ID `Guid` de l'entité. Ne peut pas être `null`.|
| `cancellationToken`| Jeton d'annulation optionnel.                   |

**Retourne :** `Task<TEntity>` → L'entité si elle existe et n'est pas soft-deleted ; sinon, `null`.

**Exceptions :**

| Exception               | Condition                       |
|-------------------------|---------------------------------|
| `ArgumentNullException` | Si `id` est `null`.             |

**Exemple :**

```csharp
var product = await repository.GetByIdAsync<Product>(productId);
if (product != null) Console.WriteLine($"Produit trouvé : {product.Name}");
```

**Exemple de test unitaire :**

```csharp
[Fact]
public async Task GetByIdAsync_Guid_ShouldReturnEntity_WhenExists()
{
    using var context = GetDbContext(nameof(GetByIdAsync_Guid_ShouldReturnEntity_WhenExists));
    var repo = new Repository<TestDbContext>(context);
    var product = new Product { Name = "TestProduct" };
    await context.Products.AddAsync(product);
    await context.SaveChangesAsync();

    var result = await repo.GetByIdAsync<Product>(product.Id);

    Assert.NotNull(result);
    Assert.Equal(product.Name, result.Name);
}
```

### 2. `GetByIdAsync<TEntity>(Guid? id, Func<IQueryable<TEntity>, IIncludableQueryable<TEntity, object>> includes, CancellationToken cancellationToken = default)`

Récupère une entité par son identifiant `Guid` avec des relations incluses.

**Paramètres :**

| Paramètre          | Description                                      |
|--------------------|--------------------------------------------------|
| `id`               | L'ID `Guid` de l'entité. Ne peut pas être `null`.|
| `includes`         | Expression pour inclure des relations (ex. `q => q.Include(c => c.Orders)`). |
| `cancellationToken`| Jeton d'annulation optionnel.                   |

**Retourne :** `Task<TEntity>` → L'entité avec ses relations, ou `null` si non trouvée.

**Exceptions :**

| Exception               | Condition                       |
|-------------------------|---------------------------------|
| `ArgumentNullException` | Si `id` est `null`.             |

**Exemple :**

```csharp
var customer = await repository.GetByIdAsync<Customer>(customerId, q => q.Include(c => c.Orders));
if (customer != null) Console.WriteLine($"Client trouvé avec {customer.Orders.Count} commandes.");
```

**Exemple de test unitaire :**

```csharp
[Fact]
public async Task GetByIdAsync_Guid_WithIncludes_ShouldReturnEntityWithRelatedData()
{
    using var context = GetDbContext(nameof(GetByIdAsync_Guid_WithIncludes_ShouldReturnEntityWithRelatedData));
    var repo = new Repository<TestDbContext>(context);
    var customer = new Customer { Name = "TestCustomer" };
    var order = new Order { Description = "TestOrder", CustomerId = customer.Id };
    customer.Orders.Add(order);
    await context.Customers.AddAsync(customer);
    await context.Orders.AddAsync(order);
    await context.SaveChangesAsync();

    var result = await repo.GetByIdAsync<Customer>(customer.Id, q => q.Include(c => c.Orders));

    Assert.NotNull(result);
    Assert.Single(result.Orders);
}
```

### 3. `GetByIdAsync<TEntity>(Guid? id, bool asNoTracking, CancellationToken cancellationToken = default)`

Récupère une entité par son identifiant `Guid` avec option de suivi désactivé.

**Paramètres :**

| Paramètre          | Description                                      |
|--------------------|--------------------------------------------------|
| `id`               | L'ID `Guid` de l'entité. Ne peut pas être `null`.|
| `asNoTracking`     | Si `true`, l'entité n'est pas suivie par le contexte. |
| `cancellationToken`| Jeton d'annulation optionnel.                   |

**Retourne :** `Task<TEntity>` → L'entité, ou `null` si non trouvée.

**Exceptions :**

| Exception               | Condition                       |
|-------------------------|---------------------------------|
| `ArgumentNullException` | Si `id` est `null`.             |

**Exemple :**

```csharp
var product = await repository.GetByIdAsync<Product>(productId, asNoTracking: true);
if (product != null) Console.WriteLine($"Produit trouvé : {product.Name} (non suivi)");
```

**Exemple de test unitaire :**

```csharp
[Fact]
public async Task GetByIdAsync_Guid_AsNoTracking_ShouldReturnEntity()
{
    using var context = GetDbContext(nameof(GetByIdAsync_Guid_AsNoTracking_ShouldReturnEntity));
    var repo = new Repository<TestDbContext>(context);
    var product = new Product { Name = "NoTrackingProduct" };
    await context.Products.AddAsync(product);
    await context.SaveChangesAsync();

    var result = await repo.GetByIdAsync<Product>(product.Id, asNoTracking: true);

    Assert.NotNull(result);
    Assert.Equal(product.Name, result.Name);
    Assert.Equal(EntityState.Detached, context.Entry(result).State);
}
```

### 4. `GetByIdAsync<TEntity>(Guid? id, Func<IQueryable<TEntity>, IIncludableQueryable<TEntity, object>> includes, bool asNoTracking, CancellationToken cancellationToken = default)`

Récupère une entité par son identifiant `Guid` avec relations et option de suivi désactivé.

**Paramètres :**

| Paramètre          | Description                                      |
|--------------------|--------------------------------------------------|
| `id`               | L'ID `Guid` de l'entité. Ne peut pas être `null`.|
| `includes`         | Expression pour inclure des relations.          |
| `asNoTracking`     | Si `true`, l'entité n'est pas suivie.           |
| `cancellationToken`| Jeton d'annulation optionnel.                   |

**Retourne :** `Task<TEntity>` → L'entité avec ses relations, ou `null` si non trouvée.

**Exceptions :**

| Exception               | Condition                       |
|-------------------------|---------------------------------|
| `ArgumentNullException` | Si `id` est `null`.             |

**Exemple :**

```csharp
var customer = await repository.GetByIdAsync<Customer>(
    customerId,
    q => q.Include(c => c.Orders),
    asNoTracking: true);
if (customer != null) Console.WriteLine($"Client trouvé avec {customer.Orders.Count} commandes (non suivi).");
```

**Exemple de test unitaire :**

```csharp
[Fact]
public async Task GetByIdAsync_Guid_WithIncludesAndNoTracking_ShouldReturnEntity()
{
    using var context = GetDbContext(nameof(GetByIdAsync_Guid_WithIncludesAndNoTracking_ShouldReturnEntity));
    var repo = new Repository<TestDbContext>(context);
    var customer = new Customer { Name = "TestCustomer" };
    var order = new Order { Description = "TestOrder", CustomerId = customer.Id };
    customer.Orders.Add(order);
    await context.Customers.AddAsync(customer);
    await context.Orders.AddAsync(order);
    await context.SaveChangesAsync();

    var result = await repo.GetByIdAsync<Customer>(
        customer.Id,
        q => q.Include(c => c.Orders),
        asNoTracking: true);

    Assert.NotNull(result);
    Assert.Single(result.Orders);
    Assert.Equal(EntityState.Detached, context.Entry(result).State);
}
```

### 5. `GetByIdAsync<TEntity, TProjectedType>(Guid? id, Expression<Func<TEntity, TProjectedType>> selectExpression, CancellationToken cancellationToken = default)`

Récupère une projection d'une entité par son identifiant `Guid`.

**Paramètres :**

| Paramètre          | Description                                      |
|--------------------|--------------------------------------------------|
| `id`               | L'ID `Guid` de l'entité. Ne peut pas être `null`.|
| `selectExpression` | Expression de projection (ex. `p => p.Name`).   |
| `cancellationToken`| Jeton d'annulation optionnel.                   |

**Retourne :** `Task<TProjectedType>` → La projection, ou `null` si non trouvée.

**Exceptions :**

| Exception               | Condition                       |
|-------------------------|---------------------------------|
| `ArgumentNullException` | Si `id` ou `selectExpression` est `null`. |

**Exemple :**

```csharp
var productName = await repository.GetByIdAsync<Product, string>(
    productId,
    p => p.Name);
if (productName != null) Console.WriteLine($"Nom du produit : {productName}");
```

**Exemple de test unitaire :**

```csharp
[Fact]
public async Task GetByIdAsync_Projected_ShouldReturnProjectedEntity()
{
    using var context = GetDbContext(nameof(GetByIdAsync_Projected_ShouldReturnProjectedEntity));
    var repo = new Repository<TestDbContext>(context);
    var product = new Product { Name = "TestProduct" };
    await context.Products.AddAsync(product);
    await context.SaveChangesAsync();

    var result = await repo.GetByIdAsync<Product, string>(
        product.Id,
        p => p.Name);

    Assert.Equal(product.Name, result);
}
```

### 6. `GetByIdAsync<TEntity>(object id, Func<IQueryable<TEntity>, IIncludableQueryable<TEntity, object>> includes = null, bool asNoTracking = false, CancellationToken cancellationToken = default)`

Récupère une entité par sa clé primaire (tout type) avec options d'inclusion et de suivi.

**Paramètres :**

| Paramètre          | Description                                      |
|--------------------|--------------------------------------------------|
| `id`               | La clé primaire (ex. `Guid`, `int`). Ne peut pas être `null`. |
| `includes`         | Expression pour inclure des relations (optionnel). |
| `asNoTracking`     | Si `true`, l'entité n'est pas suivie (optionnel). |
| `cancellationToken`| Jeton d'annulation optionnel.                   |

**Retourne :** `Task<TEntity>` → L'entité, ou `null` si non trouvée.

**Exceptions :**

| Exception               | Condition                       |
|-------------------------|---------------------------------|
| `ArgumentNullException` | Si `id` est `null`.             |

**Exemple :**

```csharp
var product = await repository.GetByIdAsync<Product>((object)productId, asNoTracking: true);
if (product != null) Console.WriteLine($"Produit trouvé : {product.Name}");
```

**Exemple de test unitaire :**

```csharp
[Fact]
public async Task GetByIdAsync_Object_AsNoTracking_ShouldReturnEntity()
{
    using var context = GetDbContext(nameof(GetByIdAsync_Object_AsNoTracking_ShouldReturnEntity));
    var repo = new Repository<TestDbContext>(context);
    var product = new Product { Name = "TestProduct" };
    await context.Products.AddAsync(product);
    await context.SaveChangesAsync();

    var result = await repo.GetByIdAsync<Product>((object)product.Id, asNoTracking: true);

    Assert.NotNull(result);
    Assert.Equal(product.Name, result.Name);
}
```

### 7. `GetByIdsAsync<TEntity>(IEnumerable<object> ids, bool asNoTracking = false, CancellationToken cancellationToken = default)`

Récupère plusieurs entités par leurs clés primaires.

**Paramètres :**

| Paramètre          | Description                                      |
|--------------------|--------------------------------------------------|
| `ids`              | Liste des clés primaires.                       |
| `asNoTracking`     | Si `true`, les entités ne sont pas suivies.     |
| `cancellationToken`| Jeton d'annulation optionnel.                   |

**Retourne :** `Task<List<TEntity>>` → Liste des entités non soft-deleted, ou vide si aucune correspondance.

**Exemple :**

```csharp
var ids = new List<object> { productId1, productId2 };
var products = await repository.GetByIdsAsync<Product>(ids);
Console.WriteLine($"Produits trouvés : {products.Count}");
```

**Exemple de test unitaire :**

```csharp
[Fact]
public async Task GetByIdsAsync_ShouldReturnAllEntities()
{
    using var context = GetDbContext(nameof(GetByIdsAsync_ShouldReturnAllEntities));
    var repo = new Repository<TestDbContext>(context);
    var products = new List<Product>
    {
        new Product { Name = "P1" },
        new Product { Name = "P2" },
        new Product { Name = "P3" }
    };
    await context.Products.AddRangeAsync(products);
    await context.SaveChangesAsync();
    var ids = products.Select(p => (object)p.Id).ToList();

    var results = await repo.GetByIdsAsync<Product>(ids);

    Assert.Equal(3, results.Count);
}
```

### 8. `GetOnlyAsync<TEntity, TProperty>(object id, Expression<Func<TEntity, TProperty>> propertySelector, CancellationToken cancellationToken = default)`

Récupère une propriété spécifique d'une entité par sa clé primaire.

**Paramètres :**

| Paramètre          | Description                                      |
|--------------------|--------------------------------------------------|
| `id`               | La clé primaire de l'entité.                    |
| `propertySelector` | Expression pour sélectionner la propriété (ex. `p => p.Name`). |
| `cancellationToken`| Jeton d'annulation optionnel.                   |

**Retourne :** `Task<TProperty>` → La valeur de la propriété, ou `default` si non trouvée.

**Exemple :**

```csharp
var name = await repository.GetOnlyAsync<Product, string>(productId, p => p.Name);
if (name != null) Console.WriteLine($"Nom du produit : {name}");
```

**Exemple de test unitaire :**

```csharp
[Fact]
public async Task GetOnlyAsync_ShouldReturnPropertyValue()
{
    using var context = GetDbContext(nameof(GetOnlyAsync_ShouldReturnPropertyValue));
    var repo = new Repository<TestDbContext>(context);
    var product = new Product { Name = "SinglePropertyProduct" };
    await context.Products.AddAsync(product);
    await context.SaveChangesAsync();

    var name = await repo.GetOnlyAsync<Product, string>(product.Id, p => p.Name);

    Assert.Equal(product.Name, name);
}
```

### 9. `TryGetByIdAsync<TEntity>(object id, CancellationToken cancellationToken = default)`

Tente de récupérer une entité par sa clé primaire sans lever d'exception.

**Paramètres :**

| Paramètre          | Description                                      |
|--------------------|--------------------------------------------------|
| `id`               | La clé primaire de l'entité.                    |
| `cancellationToken`| Jeton d'annulation optionnel.                   |

**Retourne :** `Task<(bool Success, TEntity Entity)>` → `(true, entité)` si trouvée ; `(false, null)` sinon.

**Exemple :**

```csharp
var (success, product) = await repository.TryGetByIdAsync<Product>(productId);
if (success) Console.WriteLine($"Produit trouvé : {product.Name}");
```

**Exemple de test unitaire :**

```csharp
[Fact]
public async Task TryGetByIdAsync_ShouldReturnTrue_WhenEntityExists()
{
    using var context = GetDbContext(nameof(TryGetByIdAsync_ShouldReturnTrue_WhenEntityExists));
    var repo = new Repository<TestDbContext>(context);
    var product = new Product { Name = "SafeAccessProduct" };
    await context.Products.AddAsync(product);
    await context.SaveChangesAsync();

    var (success, entity) = await repo.TryGetByIdAsync<Product>(product.Id);

    Assert.True(success);
    Assert.NotNull(entity);
    Assert.Equal(product.Name, entity.Name);
}
```

### 10. `GetByIdOrDefaultAsync<TEntity>(object id, CancellationToken cancellationToken = default)`

Récupère une entité par sa clé primaire (alias sémantique).

**Paramètres :**

| Paramètre          | Description                                      |
|--------------------|--------------------------------------------------|
| `id`               | La clé primaire de l'entité.                    |
| `cancellationToken`| Jeton d'annulation optionnel.                   |

**Retourne :** `Task<TEntity>` → L'entité, ou `null` si non trouvée.

**Exemple :**

```csharp
var product = await repository.GetByIdOrDefaultAsync<Product>(productId);
if (product != null) Console.WriteLine($"Produit trouvé : {product.Name}");
```

**Exemple de test unitaire :**

```csharp
[Fact]
public async Task GetByIdOrDefaultAsync_ShouldReturnEntity_WhenExists()
{
    using var context = GetDbContext(nameof(GetByIdOrDefaultAsync_ShouldReturnEntity_WhenExists));
    var repo = new Repository<TestDbContext>(context);
    var product = new Product { Name = "TestProduct" };
    await context.Products.AddAsync(product);
    await context.SaveChangesAsync();

    var result = await repo.GetByIdOrDefaultAsync<Product>(product.Id);

    Assert.NotNull(result);
    Assert.Equal(product.Name, result.Name);
}
```

### 11. `FindByIdAsync<TEntity>(object id, CancellationToken cancellationToken = default)`

Récupère une entité par sa clé primaire (alias sémantique).

**Paramètres :**

| Paramètre          | Description                                      |
|--------------------|--------------------------------------------------|
| `id`               | La clé primaire de l'entité.                    |
| `cancellationToken`| Jeton d'annulation optionnel.                   |

**Retourne :** `Task<TEntity>` → L'entité, ou `null` si non trouvée.

**Exemple :**

```csharp
var product = await repository.FindByIdAsync<Product>(productId);
if (product != null) Console.WriteLine($"Produit trouvé : {product.Name}");
```

**Exemple de test unitaire :**

```csharp
[Fact]
public async Task FindByIdAsync_ShouldReturnEntity_WhenExists()
{
    using var context = GetDbContext(nameof(FindByIdAsync_ShouldReturnEntity_WhenExists));
    var repo = new Repository<TestDbContext>(context);
    var product = new Product { Name = "TestProduct" };
    await context.Products.AddAsync(product);
    await context.SaveChangesAsync();

    var result = await repo.FindByIdAsync<Product>(product.Id);

    Assert.NotNull(result);
    Assert.Equal(product.Name, result.Name);
}
```

---

## 📌 Bonnes Pratiques

- ✅ Utiliser `GetByIdAsync` pour vérifier l'existence avant une mise à jour ou suppression → Évite les erreurs inutiles.
- ✅ Préférer `asNoTracking` pour les lectures seules → Réduit la surcharge du suivi des entités.
- ✅ Utiliser `includes` pour charger les relations nécessaires en une seule requête → Évite les requêtes multiples.
- ✅ Préférer `GetOnlyAsync` pour récupérer une seule propriété → Plus performant que charger l'entité entière.
- ✅ Utiliser `TryGetByIdAsync` pour une récupération sécurisée sans gestion d'exceptions → Idéal pour les flux où les erreurs sont attendues.
- ✅ Toujours passer un `CancellationToken` pour les opérations longues → Permet l'annulation en cas de timeout.
- ✅ Ajouter des tests unitaires pour chaque surcharge → Vérifie les cas limites (voir exemples ci-dessus).
- ✅ Vérifier que les entités soft-deleted sont exclues → Assure la cohérence des données actives.
- ✅ Former l'équipe sur l'utilisation des projections (`GetByIdAsync<T, TProjectedType>`) → Optimise les performances pour les requêtes spécifiques.