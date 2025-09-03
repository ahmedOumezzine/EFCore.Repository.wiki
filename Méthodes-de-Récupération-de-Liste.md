# 📋 Méthodes de Récupération de Listes dans le Repository

Cette page décrit les méthodes disponibles dans le repository pour récupérer des listes d'entités à partir de la base de données. Ces méthodes prennent en charge le **filtrage**, la **projection** (DTO), la **pagination**, l'**inclusion de relations**, les **spécifications**, et respectent le **soft delete** en excluant automatiquement les entités marquées comme supprimées (`IsDeleted = true`).

> ⚠️ **Respect du soft delete** : Toutes les méthodes excluent automatiquement les entités où `IsDeleted == true`, sauf pour `GetDeletedListAsync`.

---

## 🧩 Méthodes Disponibles

### 1. `GetListAsync<TEntity>(CancellationToken cancellationToken = default)`

Récupère **toutes les entités actives** du type spécifié, sans filtre supplémentaire.

**Paramètres :**

| Paramètre          | Description                                      |
|--------------------|--------------------------------------------------|
| `cancellationToken`| Jeton d'annulation optionnel pour interrompre la requête. |

**Retourne :** `Task<List<TEntity>>` → Liste des entités non soft-deleted. Retourne une liste vide si aucune entité n'est trouvée.

**Exceptions :** Aucune.

**Exemple :**

```csharp
var products = await repository.GetListAsync<Product>();
Console.WriteLine($"Produits trouvés : {products.Count}");
```

**Exemple de test unitaire :**

```csharp
[Fact]
public async Task GetListAsync_ShouldReturnAllActiveEntities()
{
    using var context = GetDbContext(nameof(GetListAsync_ShouldReturnAllActiveEntities));
    var repo = new Repository<TestDbContext>(context);
    await context.Products.AddRangeAsync(
        new Product { Name = "P1" },
        new Product { Name = "P2" },
        new Product { Name = "P3", IsDeleted = true });
    await context.SaveChangesAsync();

    var result = await repo.GetListAsync<Product>();

    Assert.Equal(2, result.Count);
    Assert.All(result, p => Assert.False(p.IsDeleted));
}
```

---

### 2. `GetListAsync<TEntity>(bool asNoTracking, CancellationToken cancellationToken = default)`

Récupère une liste d'entités avec ou sans suivi (**tracking**) pour optimiser les performances.

**Paramètres :**

| Paramètre          | Description                                      |
|--------------------|--------------------------------------------------|
| `asNoTracking`     | Si `true`, les entités ne sont pas suivies par le contexte (meilleures performances pour les lectures seules). |
| `cancellationToken`| Jeton d'annulation optionnel.                   |

**Retourne :** `Task<List<TEntity>>` → Liste des entités non soft-deleted.

**Exceptions :** Aucune.

**Exemple :**

```csharp
var products = await repository.GetListAsync<Product>(asNoTracking: true);
foreach (var product in products)
{
    Console.WriteLine($"Produit : {product.Name} (non suivi)");
}
```

**Exemple de test unitaire :**

```csharp
[Fact]
public async Task GetListAsync_AsNoTracking_ShouldReturnDetachedEntities()
{
    using var context = GetDbContext(nameof(GetListAsync_AsNoTracking_ShouldReturnDetachedEntities));
    var repo = new Repository<TestDbContext>(context);
    await context.Products.AddAsync(new Product { Name = "P1" });
    await context.SaveChangesAsync();

    var result = await repo.GetListAsync<Product>(asNoTracking: true);

    Assert.Single(result);
    Assert.Equal(EntityState.Detached, context.Entry(result.First()).State);
}
```

---

### 3. `GetListAsync<TEntity>(Func<IQueryable<TEntity>, IIncludableQueryable<TEntity, object>> includes, CancellationToken cancellationToken = default)`

Récupère une liste en chargeant des **relations associées** (ex. `Category`, `Orders`).

**Paramètres :**

| Paramètre          | Description                                      |
|--------------------|--------------------------------------------------|
| `includes`         | Fonction pour inclure des relations (ex. `q => q.Include(p => p.Category)`). |
| `cancellationToken`| Jeton d'annulation optionnel.                   |

**Retourne :** `Task<List<TEntity>>` → Liste des entités non soft-deleted avec leurs relations.

**Exceptions :** Aucune.

**Exemple :**

```csharp
var products = await repository.GetListAsync<Product>(
    query => query.Include(p => p.Category));
foreach (var product in products)
{
    Console.WriteLine($"Produit : {product.Name}, Catégorie : {product.Category?.Name}");
}
```

**Exemple de test unitaire :**

```csharp
[Fact]
public async Task GetListAsync_WithIncludes_ShouldReturnEntitiesWithRelatedData()
{
    using var context = GetDbContext(nameof(GetListAsync_WithIncludes_ShouldReturnEntitiesWithRelatedData));
    var repo = new Repository<TestDbContext>(context);
    var product = new Product { Name = "P1", Category = new Category { Name = "Electronics" } };
    await context.Products.AddAsync(product);
    await context.SaveChangesAsync();

    var result = await repo.GetListAsync<Product>(q => q.Include(p => p.Category));

    Assert.Single(result);
    Assert.Equal("Electronics", result.First().Category.Name);
}
```

---

### 4. `GetListAsync<TEntity>(Expression<Func<TEntity, bool>> condition, CancellationToken cancellationToken = default)`

Récupère une liste filtrée selon une **condition LINQ**.

**Paramètres :**

| Paramètre          | Description                                      |
|--------------------|--------------------------------------------------|
| `condition`        | Condition LINQ pour filtrer (ex. `p => p.Price > 100`). Peut être `null`. |
| `cancellationToken`| Jeton d'annulation optionnel.                   |

**Retourne :** `Task<List<TEntity>>` → Liste des entités non soft-deleted correspondant à la condition.

**Exceptions :** Aucune.

**Exemple :**

```csharp
var expensiveProducts = await repository.GetListAsync<Product>(p => p.Price > 100);
Console.WriteLine($"Produits coûteux : {expensiveProducts.Count}");
```

**Exemple de test unitaire :**

```csharp
[Fact]
public async Task GetListAsync_WithCondition_ShouldReturnFilteredEntities()
{
    using var context = GetDbContext(nameof(GetListAsync_WithCondition_ShouldReturnFilteredEntities));
    var repo = new Repository<TestDbContext>(context);
    await context.Products.AddRangeAsync(
        new Product { Name = "P1", Price = 150 },
        new Product { Name = "P2", Price = 50 });
    await context.SaveChangesAsync();

    var result = await repo.GetListAsync<Product>(p => p.Price > 100);

    Assert.Single(result);
    Assert.Equal("P1", result.First().Name);
}
```

---

### 5. `GetListAsync<TEntity>(Specification<TEntity> specification, CancellationToken cancellationToken = default)`

Récupère une liste en appliquant une **spécification réutilisable** contenant filtres, inclusions, ou tri.

**Paramètres :**

| Paramètre          | Description                                      |
|--------------------|--------------------------------------------------|
| `specification`    | Spécification avec filtres, includes, ou tri. Ne peut pas être `null`. |
| `cancellationToken`| Jeton d'annulation optionnel.                   |

**Retourne :** `Task<List<TEntity>>` → Liste des entités non soft-deleted correspondant à la spécification.

**Exceptions :**

| Exception               | Condition                       |
|-------------------------|---------------------------------|
| `ArgumentNullException` | Si `specification` est `null`.   |

**Exemple :**

```csharp
var spec = new ProductActiveSpecification();
var activeProducts = await repository.GetListAsync(spec);
Console.WriteLine($"Produits actifs : {activeProducts.Count}");
```

**Exemple de test unitaire :**

```csharp
[Fact]
public async Task GetListAsync_WithSpecification_ShouldReturnFilteredEntities()
{
    using var context = GetDbContext(nameof(GetListAsync_WithSpecification_ShouldReturnFilteredEntities));
    var repo = new Repository<TestDbContext>(context);
    await context.Products.AddRangeAsync(
        new Product { Name = "P1", IsActive = true },
        new Product { Name = "P2", IsActive = false });
    await context.SaveChangesAsync();
    var spec = new Specification<Product>(q => q.Where(p => p.IsActive));

    var result = await repo.GetListAsync(spec);

    Assert.Single(result);
    Assert.True(result.First().IsActive);
}
```

---

### 6. `GetListAsync<TEntity, TProjectedType>(Expression<Func<TEntity, TProjectedType>> selectExpression, CancellationToken cancellationToken = default)`

Récupère une liste **projetée** vers un DTO, sans charger toute l'entité.

**Paramètres :**

| Paramètre          | Description                                      |
|--------------------|--------------------------------------------------|
| `selectExpression` | Expression de projection (ex. `p => new ProductDto { Name = p.Name }`). Ne peut pas être `null`. |
| `cancellationToken`| Jeton d'annulation optionnel.                   |

**Retourne :** `Task<List<TProjectedType>>` → Liste des objets projetés.

**Exceptions :**

| Exception               | Condition                       |
|-------------------------|---------------------------------|
| `ArgumentNullException` | Si `selectExpression` est `null`. |

**Exemple :**

```csharp
var dtos = await repository.GetListAsync<Product, ProductDto>(
    p => new ProductDto { Name = p.Name, Price = p.Price });
foreach (var dto in dtos)
{
    Console.WriteLine($"Produit : {dto.Name}, Prix : {dto.Price}");
}
```

**Exemple de test unitaire :**

```csharp
[Fact]
public async Task GetListAsync_Projected_ShouldReturnProjectedEntities()
{
    using var context = GetDbContext(nameof(GetListAsync_Projected_ShouldReturnProjectedEntities));
    var repo = new Repository<TestDbContext>(context);
    await context.Products.AddAsync(new Product { Name = "P1", Price = 100 });
    await context.SaveChangesAsync();

    var result = await repo.GetListAsync<Product, ProductDto>(
        p => new ProductDto { Name = p.Name, Price = p.Price });

    Assert.Single(result);
    Assert.Equal("P1", result.First().Name);
}
```

---

### 7. `GetListAsync<TEntity, TProjectedType>(Expression<Func<TEntity, bool>> condition, Expression<Func<TEntity, TProjectedType>> selectExpression, CancellationToken cancellationToken = default)`

Récupère une liste **filtrée et projetée** vers un DTO.

**Paramètres :**

| Paramètre          | Description                                      |
|--------------------|--------------------------------------------------|
| `condition`        | Condition LINQ pour filtrer (ex. `p => p.Price > 100`). Peut être `null`. |
| `selectExpression` | Expression de projection. Ne peut pas être `null`. |
| `cancellationToken`| Jeton d'annulation optionnel.                   |

**Retourne :** `Task<List<TProjectedType>>` → Liste des objets projetés correspondant à la condition.

**Exceptions :**

| Exception               | Condition                       |
|-------------------------|---------------------------------|
| `ArgumentNullException` | Si `selectExpression` est `null`. |

**Exemple :**

```csharp
var dtos = await repository.GetListAsync<Product, ProductDto>(
    p => p.Price > 100,
    p => new ProductDto { Name = p.Name, Price = p.Price });
Console.WriteLine($"Produits coûteux : {dtos.Count}");
```

**Exemple de test unitaire :**

```csharp
[Fact]
public async Task GetListAsync_WithConditionAndProjection_ShouldReturnFilteredProjectedEntities()
{
    using var context = GetDbContext(nameof(GetListAsync_WithConditionAndProjection_ShouldReturnFilteredProjectedEntities));
    var repo = new Repository<TestDbContext>(context);
    await context.Products.AddRangeAsync(
        new Product { Name = "P1", Price = 150 },
        new Product { Name = "P2", Price = 50 });
    await context.SaveChangesAsync();

    var result = await repo.GetListAsync<Product, ProductDto>(
        p => p.Price > 100,
        p => new ProductDto { Name = p.Name, Price = p.Price });

    Assert.Single(result);
    Assert.Equal("P1", result.First().Name);
}
```

---

### 8. `GetListAsync<TEntity>(PaginationSpecification<TEntity> specification, CancellationToken cancellationToken = default)`

Récupère une liste **paginée** selon une spécification.

**Paramètres :**

| Paramètre          | Description                                      |
|--------------------|--------------------------------------------------|
| `specification`    | Spécification avec `PageIndex`, `PageSize`, filtres, et tri. Ne peut pas être `null`. |
| `cancellationToken`| Jeton d'annulation optionnel.                   |

**Retourne :** `Task<PaginatedList<TEntity>>` → Objet contenant les entités paginées, le nombre total de pages, et des métadonnées (`HasNextPage`, `TotalCount`).

**Exceptions :**

| Exception                    | Condition                                    |
|------------------------------|----------------------------------------------|
| `ArgumentNullException`      | Si `specification` est `null`.                |
| `ArgumentOutOfRangeException`| Si `PageIndex < 1` ou `PageSize < 1`.        |

**Exemple :**

```csharp
var spec = new PaginationSpecification<Product>(pageIndex: 1, pageSize: 10);
var paginated = await repository.GetListAsync(spec);
Console.WriteLine($"Page 1 : {paginated.Items.Count} produits, Total : {paginated.TotalCount}");
```

**Exemple de test unitaire :**

```csharp
[Fact]
public async Task GetListAsync_WithPagination_ShouldReturnPaginatedEntities()
{
    using var context = GetDbContext(nameof(GetListAsync_WithPagination_ShouldReturnPaginatedEntities));
    var repo = new Repository<TestDbContext>(context);
    await context.Products.AddRangeAsync(
        new Product { Name = "P1" },
        new Product { Name = "P2" });
    await context.SaveChangesAsync();
    var spec = new PaginationSpecification<Product>(1, 1);

    var result = await repo.GetListAsync(spec);

    Assert.Single(result.Items);
    Assert.Equal(2, result.TotalCount);
}
```

---

### 9. `GetListAsync<TEntity, TProjectedType>(PaginationSpecification<TEntity> specification, Expression<Func<TEntity, TProjectedType>> selectExpression, CancellationToken cancellationToken = default)`

Récupère une liste **paginée et projetée** vers un DTO.

**Paramètres :**

| Paramètre          | Description                                      |
|--------------------|--------------------------------------------------|
| `specification`    | Spécification de pagination. Ne peut pas être `null`. |
| `selectExpression` | Expression de projection. Ne peut pas être `null`. |
| `cancellationToken`| Jeton d'annulation optionnel.                   |

**Retourne :** `Task<PaginatedList<TProjectedType>>` → Objet contenant les DTOs paginés et métadonnées.

**Exceptions :**

| Exception                    | Condition                                    |
|------------------------------|----------------------------------------------|
| `ArgumentNullException`      | Si `specification` ou `selectExpression` est `null`. |
| `ArgumentOutOfRangeException`| Si `PageIndex < 1` ou `PageSize < 1`.        |

**Exemple :**

```csharp
var spec = new PaginationSpecification<Product>(1, 10);
var paginatedDtos = await repository.GetListAsync<Product, ProductDto>(
    spec,
    p => new ProductDto { Name = p.Name, Price = p.Price });
Console.WriteLine($"Page 1 : {paginatedDtos.Items.Count} DTOs");
```

**Exemple de test unitaire :**

```csharp
[Fact]
public async Task GetListAsync_WithPaginationAndProjection_ShouldReturnPaginatedProjectedEntities()
{
    using var context = GetDbContext(nameof(GetListAsync_WithPaginationAndProjection_ShouldReturnPaginatedProjectedEntities));
    var repo = new Repository<TestDbContext>(context);
    await context.Products.AddRangeAsync(
        new Product { Name = "P1", Price = 100 },
        new Product { Name = "P2", Price = 200 });
    await context.SaveChangesAsync();
    var spec = new PaginationSpecification<Product>(1, 1);

    var result = await repo.GetListAsync<Product, ProductDto>(
        spec,
        p => new ProductDto { Name = p.Name, Price = p.Price });

    Assert.Single(result.Items);
    Assert.Equal(2, result.TotalCount);
}
```

---

## 🚀 Méthodes Avancées (Recommandées)

### 10. `GetDeletedListAsync<TEntity>(CancellationToken cancellationToken = default)`

Récupère les entités **soft-deleted** pour des besoins d'audit ou de restauration.

**Paramètres :**

| Paramètre          | Description                                      |
|--------------------|--------------------------------------------------|
| `cancellationToken`| Jeton d'annulation optionnel.                   |

**Retourne :** `Task<List<TEntity>>` → Liste des entités marquées comme supprimées.

**Exceptions :** Aucune.

**Exemple :**

```csharp
var deletedProducts = await repository.GetDeletedListAsync<Product>();
Console.WriteLine($"Produits supprimés : {deletedProducts.Count}");
```

**Exemple de test unitaire :**

```csharp
[Fact]
public async Task GetDeletedListAsync_ShouldReturnSoftDeletedEntities()
{
    using var context = GetDbContext(nameof(GetDeletedListAsync_ShouldReturnSoftDeletedEntities));
    var repo = new Repository<TestDbContext>(context);
    await context.Products.AddRangeAsync(
        new Product { Name = "P1" },
        new Product { Name = "P2", IsDeleted = true });
    await context.SaveChangesAsync();

    var result = await repo.GetDeletedListAsync<Product>();

    Assert.Single(result);
    Assert.True(result.First().IsDeleted);
}
```

---

### 11. `GetDistinctByAsync<TEntity, TKey>(Expression<Func<TEntity, TKey>> keySelector, CancellationToken cancellationToken = default)`

Récupère les valeurs **uniques** d'une propriété (ex. catégories distinctes).

**Paramètres :**

| Paramètre          | Description                                      |
|--------------------|--------------------------------------------------|
| `keySelector`      | Expression pour sélectionner la propriété (ex. `p => p.Category`). Ne peut pas être `null`. |
| `cancellationToken`| Jeton d'annulation optionnel.                   |

**Retourne :** `Task<List<TKey>>` → Liste des valeurs uniques non soft-deleted.

**Exceptions :**

| Exception               | Condition                       |
|-------------------------|---------------------------------|
| `ArgumentNullException` | Si `keySelector` est `null`.     |

**Exemple :**

```csharp
var categories = await repository.GetDistinctByAsync<Product, string>(p => p.Category);
Console.WriteLine($"Catégories uniques : {string.Join(", ", categories)}");
```

**Exemple de test unitaire :**

```csharp
[Fact]
public async Task GetDistinctByAsync_ShouldReturnUniqueValues()
{
    using var context = GetDbContext(nameof(GetDistinctByAsync_ShouldReturnUniqueValues));
    var repo = new Repository<TestDbContext>(context);
    await context.Products.AddRangeAsync(
        new Product { Name = "P1", Category = "Electronics" },
        new Product { Name = "P2", Category = "Electronics" },
        new Product { Name = "P3", Category = "Books" });
    await context.SaveChangesAsync();

    var result = await repo.GetDistinctByAsync<Product, string>(p => p.Category);

    Assert.Equal(2, result.Count);
    Assert.Contains("Electronics", result);
    Assert.Contains("Books", result);
}
```

---

### 12. `TryGetListAsync<TEntity>(Expression<Func<TEntity, bool>> condition = null, CancellationToken cancellationToken = default)`

Tente de récupérer une liste sans lever d'exception, pour une récupération sécurisée.

**Paramètres :**

| Paramètre          | Description                                      |
|--------------------|--------------------------------------------------|
| `condition`        | Condition LINQ optionnelle pour filtrer.        |
| `cancellationToken`| Jeton d'annulation optionnel.                   |

**Retourne :** `Task<(bool Success, List<TEntity> Items)>` → `(true, liste)` si réussie ; `(false, null)` en cas d'erreur.

**Exceptions :** Aucune (gère les erreurs en interne).

**Exemple :**

```csharp
var (success, items) = await repository.TryGetListAsync<Product>(p => p.IsActive);
if (success)
{
    Console.WriteLine($"Produits actifs : {items.Count}");
}
else
{
    Console.WriteLine("Erreur lors de la récupération.");
}
```

**Exemple de test unitaire :**

```csharp
[Fact]
public async Task TryGetListAsync_ShouldReturnSuccess_WhenEntitiesExist()
{
    using var context = GetDbContext(nameof(TryGetListAsync_ShouldReturnSuccess_WhenEntitiesExist));
    var repo = new Repository<TestDbContext>(context);
    await context.Products.AddAsync(new Product { Name = "P1", IsActive = true });
    await context.SaveChangesAsync();

    var (success, items) = await repo.TryGetListAsync<Product>(p => p.IsActive);

    Assert.True(success);
    Assert.Single(items);
}
```

---

## 📌 Bonnes Pratiques

- ✅ **Utiliser `asNoTracking` pour les lectures seules** : Réduit la surcharge du suivi des entités, idéal pour les API ou les rapports.
- ✅ **Préférer les projections pour les grandes listes** : Utilisez `GetListAsync<T, TProjectedType>` pour charger uniquement les données nécessaires, réduisant le trafic réseau.
- ✅ **Toujours paginer les grandes bases de données** : Utilisez `PaginationSpecification` pour éviter les `OutOfMemoryException` et optimiser les performances SQL.
- ✅ **Centraliser la logique avec des Specifications** : Réutilisez les filtres, tris, et inclusions via des classes comme `ProductActiveSpecification` pour un code maintenable.
- ✅ **Combiner pagination et projection pour les API** : Améliore la scalabilité et réduit la charge serveur (ex. `GetListAsync<T, TProjectedType>` avec pagination).
- ✅ **Utiliser `TryGetListAsync` pour les opérations batch** : Évite les exceptions non gérées dans les flux d'importation ou de traitement massif.
- ✅ **Passer un `CancellationToken` pour les opérations longues** : Permet d'annuler les requêtes en cas de timeout ou d'arrêt utilisateur.
- ✅ **Exclure explicitement les entités soft-deleted** : Vérifiez que les spécifications respectent `!IsDeleted` pour la cohérence des données.
- ✅ **Surveiller les requêtes SQL générées** : Activez le logging EF Core pour détecter les `N+1 queries` ou les inclusions inutiles.
- ✅ **Tester les cas limites** : Ajoutez des tests unitaires pour les cas comme `null`, pagination invalide, ou absence de données (voir exemples ci-dessus).
- ✅ **Documenter les spécifications** : Créez une documentation claire pour chaque `Specification` utilisée dans `GetListAsync`.