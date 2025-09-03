# Méthodes de Suppression dans le Repository

Ce repository fournit un ensemble complet de méthodes pour **supprimer, restaurer et purger** des entités, avec prise en charge du **soft delete** par défaut et du **hard delete** quand nécessaire. Toutes les entités héritent de `BaseEntity`, ce qui garantit que les propriétés `IsDeleted` et `DeletedOnUtc` sont gérées automatiquement.

> ⚠️ **Soft Delete activé par défaut**  
> Les méthodes comme `DeleteAsync`, `Remove`, etc. ne suppriment pas physiquement l'entité. Elles marquent simplement `IsDeleted = true` et `DeletedOnUtc = DateTime.UtcNow`.

---

## 🧩 Méthodes de Base (Soft Delete)

### 1. `Remove<TEntity>(TEntity entity)`

Marque une entité comme supprimée (**soft delete**) sans sauvegarder immédiatement.

**Paramètres :**

| Paramètre | Description |
|-----------|-------------|
| `entity`  | L'entité à supprimer. Ne doit pas être `null`. |

**Exceptions :**

| Exception               | Condition                       |
|-------------------------|---------------------------------|
| `ArgumentNullException` | Si `entity` est `null`.         |

**Exemple :**

```csharp
var product = await repository.GetByIdAsync<Product>(productId);
repository.Remove(product);
await repository.SaveChangesAsync();
```

**Exemple de test unitaire :**

```csharp
[Fact]
public async Task Remove_ShouldMarkEntityAsDeleted()
{
    using var context = GetDbContext(nameof(Remove_ShouldMarkEntityAsDeleted));
    var repo = new Repository<TestDbContext>(context);
    var product = new Product { Name = "TestProduct" };
    await repo.InsertAsync(product);

    repo.Remove(product);
    await context.SaveChangesAsync();

    var dbProduct = await context.Products.FindAsync(product.Id);
    Assert.True(dbProduct.IsDeleted);
    Assert.NotNull(dbProduct.DeletedOnUtc);
}
```

### 2. `Remove<TEntity>(IEnumerable<TEntity> entities)`

Marque une collection d’entités comme supprimées (soft delete) sans sauvegarder.

**Paramètres :**

| Paramètre | Description |
|-----------|-------------|
| `entities`| La collection d’entités à supprimer. Ne doit pas être `null` ou vide. |

**Exceptions :**

| Exception               | Condition                       |
|-------------------------|---------------------------------|
| `ArgumentNullException` | Si `entities` est `null` ou vide. |

**Exemple :**

```csharp
var products = await repository.GetListAsync<Product>(p => p.CategoryId == 5);
repository.Remove(products);
await repository.SaveChangesAsync();
```

**Exemple de test unitaire :**

```csharp
[Fact]
public async Task Remove_Collection_ShouldMarkEntitiesAsDeleted()
{
    using var context = GetDbContext(nameof(Remove_Collection_ShouldMarkEntitiesAsDeleted));
    var repo = new Repository<TestDbContext>(context);
    var products = new List<Product>
    {
        new Product { Name = "Product1" },
        new Product { Name = "Product2" }
    };
    await repo.InsertRangeAsync(products);

    repo.Remove(products);
    await context.SaveChangesAsync();

    var dbProducts = context.Products.ToList();
    Assert.Equal(2, dbProducts.Count);
    Assert.All(dbProducts, p => Assert.True(p.IsDeleted));
    Assert.All(dbProducts, p => Assert.NotNull(p.DeletedOnUtc));
}
```

### 3. `DeleteAsync<TEntity>(TEntity entity, CancellationToken cancellationToken = default)`

Supprime asynchrone une entité (soft delete) et sauvegarde les modifications.

**Paramètres :**

| Paramètre          | Description                                      |
|--------------------|--------------------------------------------------|
| `entity`           | L'entité à supprimer. Ne doit pas être `null`.   |
| `cancellationToken`| Jeton d'annulation optionnel.                   |

**Retourne :** `Task<int>` → Nombre de lignes affectées.

**Exemple :**

```csharp
var product = await repository.GetByIdAsync<Product>(productId);
await repository.DeleteAsync(product);
```

**Exemple de test unitaire :**

```csharp
[Fact]
public async Task DeleteAsync_ShouldSoftDeleteEntity()
{
    using var context = GetDbContext(nameof(DeleteAsync_ShouldSoftDeleteEntity));
    var repo = new Repository<TestDbContext>(context);
    var product = new Product { Name = "TestProduct" };
    await repo.InsertAsync(product);

    var affectedRows = await repo.DeleteAsync(product);

    var dbProduct = await context.Products.FindAsync(product.Id);
    Assert.Equal(1, affectedRows);
    Assert.True(dbProduct.IsDeleted);
    Assert.NotNull(dbProduct.DeletedOnUtc);
}
```

### 4. `DeleteAsync<TEntity>(IEnumerable<TEntity> entities, CancellationToken cancellationToken = default)`

Supprime asynchrone une collection d’entités (soft delete) avec sauvegarde.

**Paramètres :**

| Paramètre          | Description                                      |
|--------------------|--------------------------------------------------|
| `entities`         | La collection d’entités à supprimer. Ne doit pas être `null`. |
| `cancellationToken`| Jeton d'annulation optionnel.                   |

**Retourne :** `Task<int>` → Nombre de lignes affectées.

**Exemple :**

```csharp
var obsoleteProducts = await repository.GetListAsync<Product>(p => p.IsObsolete);
await repository.DeleteAsync(obsoleteProducts);
```

**Exemple de test unitaire :**

```csharp
[Fact]
public async Task DeleteAsync_Collection_ShouldSoftDeleteEntities()
{
    using var context = GetDbContext(nameof(DeleteAsync_Collection_ShouldSoftDeleteEntities));
    var repo = new Repository<TestDbContext>(context);
    var products = new List<Product>
    {
        new Product { Name = "Product1" },
        new Product { Name = "Product2" }
    };
    await repo.InsertRangeAsync(products);

    var affectedRows = await repo.DeleteAsync(products);

    var dbProducts = context.Products.ToList();
    Assert.Equal(2, affectedRows);
    Assert.All(dbProducts, p => Assert.True(p.IsDeleted));
    Assert.All(dbProducts, p => Assert.NotNull(p.DeletedOnUtc));
}
```

---

## ⚡ Méthodes Avancées (Recommandées)

### 5. `DeleteIfExistsAsync<TEntity>(TEntity entity, CancellationToken cancellationToken = default)`

Ne supprime que si l’entité existe en base.

**Paramètres :**

| Paramètre          | Description                                      |
|--------------------|--------------------------------------------------|
| `entity`           | L'entité à supprimer. Ne doit pas être `null`.   |
| `cancellationToken`| Jeton d'annulation optionnel.                   |

**Retourne :** `Task<bool>` → `true` si supprimée, `false` si non trouvée.

**Exemple :**

```csharp
var product = new Product { Id = productId, Name = "TestProduct" };
bool deleted = await repository.DeleteIfExistsAsync(product);
if (deleted) Console.WriteLine("Produit supprimé.");
```

**Exemple de test unitaire :**

```csharp
[Fact]
public async Task DeleteIfExistsAsync_ShouldReturnTrue_WhenEntityExists()
{
    using var context = GetDbContext(nameof(DeleteIfExistsAsync_ShouldReturnTrue_WhenEntityExists));
    var repo = new Repository<TestDbContext>(context);
    var product = new Product { Name = "TestProduct" };
    await repo.InsertAsync(product);

    var result = await repo.DeleteIfExistsAsync(product);

    Assert.True(result);
    var dbProduct = await context.Products.FindAsync(product.Id);
    Assert.True(dbProduct.IsDeleted);
    Assert.NotNull(dbProduct.DeletedOnUtc);
}
```

### 6. `TryDeleteAsync<TEntity>(TEntity entity, CancellationToken cancellationToken = default)`

Tente de supprimer sans lever d’exception.

**Paramètres :**

| Paramètre          | Description                                      |
|--------------------|--------------------------------------------------|
| `entity`           | L'entité à supprimer. Ne doit pas être `null`.   |
| `cancellationToken`| Jeton d'annulation optionnel.                   |

**Retourne :** `Task<bool>` → `true` si succès, `false` en cas d’erreur.

**Exemple :**

```csharp
var product = await repository.GetByIdAsync<Product>(productId);
bool success = await repository.TryDeleteAsync(product);
if (!success) Console.WriteLine("Échec de suppression du produit.");
```

**Exemple de test unitaire :**

```csharp
[Fact]
public async Task TryDeleteAsync_ShouldReturnTrue_OnSuccess()
{
    using var context = GetDbContext(nameof(TryDeleteAsync_ShouldReturnTrue_OnSuccess));
    var repo = new Repository<TestDbContext>(context);
    var product = new Product { Name = "TestProduct" };
    await repo.InsertAsync(product);

    var result = await repo.TryDeleteAsync(product);

    Assert.True(result);
    var dbProduct = await context.Products.FindAsync(product.Id);
    Assert.True(dbProduct.IsDeleted);
    Assert.NotNull(dbProduct.DeletedOnUtc);
}
```

### 7. `HardDeleteAsync<TEntity>(TEntity entity, CancellationToken cancellationToken = default)`

Supprime physiquement l’entité (hard delete).

**Paramètres :**

| Paramètre          | Description                                      |
|--------------------|--------------------------------------------------|
| `entity`           | L'entité à supprimer. Ne doit pas être `null`.   |
| `cancellationToken`| Jeton d'annulation optionnel.                   |

**Retourne :** `Task<int>` → Nombre de lignes affectées.

**Exemple :**

```csharp
var product = await repository.GetByIdAsync<Product>(productId);
await repository.HardDeleteAsync(product);
```

**Exemple de test unitaire :**

```csharp
[Fact]
public async Task HardDeleteAsync_ShouldPermanentlyRemoveEntity()
{
    using var context = GetDbContext(nameof(HardDeleteAsync_ShouldPermanentlyRemoveEntity));
    var repo = new Repository<TestDbContext>(context);
    var product = new Product { Name = "TestProduct" };
    await repo.InsertAsync(product);

    var affectedRows = await repo.HardDeleteAsync(product);

    Assert.Equal(1, affectedRows);
    Assert.Null(await context.Products.FindAsync(product.Id));
}
```

### 8. `DeleteFromQueryAsync<TEntity>(Expression<Func<TEntity, bool>> predicate)`

Supprime sans charger en mémoire toutes les entités correspondant au prédicat.

> ✅ EF Core 7+ requis  
> ✅ Très performant pour les grosses suppressions  
> ❌ Ne déclenche pas les événements EF (Change Tracking)

**Paramètres :**

| Paramètre | Description |
|-----------|-------------|
| `predicate` | La condition pour identifier les entités à supprimer. |

**Retourne :** `Task<int>` → Nombre de lignes affectées.

**Exemple :**

```csharp
await repository.DeleteFromQueryAsync<User>(
    u => u.IsDeleted && u.LastLogin < DateTime.UtcNow.AddMonths(-6)
);
```

**Exemple de test unitaire :**

```csharp
[Fact]
public async Task DeleteFromQueryAsync_ShouldHardDeleteMatchingEntities()
{
    using var context = GetDbContext(nameof(DeleteFromQueryAsync_ShouldHardDeleteMatchingEntities));
    var repo = new Repository<TestDbContext>(context);
    var products = new List<Product>
    {
        new Product { Name = "OldProduct", CreatedOnUtc = DateTime.UtcNow.AddYears(-3) },
        new Product { Name = "NewProduct", CreatedOnUtc = DateTime.UtcNow }
    };
    await repo.InsertRangeAsync(products);

    var deletedCount = await repo.DeleteFromQueryAsync<Product>(p => p.CreatedOnUtc < DateTime.UtcNow.AddYears(-1));

    Assert.Equal(1, deletedCount);
    Assert.Equal(1, context.Products.Count());
    Assert.Equal("NewProduct", context.Products.First().Name);
}
```

### 9. `SoftDeleteFromQueryAsync<TEntity>(Expression<Func<TEntity, bool>> predicate)`

Soft delete les entités correspondant au prédicat sans les charger en mémoire (EF Core 7+).

**Paramètres :**

| Paramètre | Description |
|-----------|-------------|
| `predicate` | La condition pour identifier les entités à marquer comme supprimées. |

**Retourne :** `Task<int>` → Nombre de lignes affectées.

**Exemple :**

```csharp
await repository.SoftDeleteFromQueryAsync<Product>(
    p => p.CreatedOnUtc < DateTime.UtcNow.AddYears(-1)
);
```

**Exemple de test unitaire :**

```csharp
[Fact]
public async Task SoftDeleteFromQueryAsync_ShouldSoftDeleteMatchingEntities()
{
    using var context = GetDbContext(nameof(SoftDeleteFromQueryAsync_ShouldSoftDeleteMatchingEntities));
    var repo = new Repository<TestDbContext>(context);
    var products = new List<Product>
    {
        new Product { Name = "OldProduct", CreatedOnUtc = DateTime.UtcNow.AddYears(-3) },
        new Product { Name = "NewProduct", CreatedOnUtc = DateTime.UtcNow }
    };
    await repo.InsertRangeAsync(products);

    var deletedCount = await repo.SoftDeleteFromQueryAsync<Product>(p => p.CreatedOnUtc < DateTime.UtcNow.AddYears(-1));

    Assert.Equal(1, deletedCount);
    Assert.True(context.Products.First(p => p.Name == "OldProduct").IsDeleted);
    Assert.False(context.Products.First(p => p.Name == "NewProduct").IsDeleted);
}
```

---

## ♻️ Méthodes de Restauration & Suppression Conditionnelle

### 10. `RestoreAsync<TEntity>(TEntity entity, CancellationToken cancellationToken = default)`

Restaure une entité soft-deleted.

**Paramètres :**

| Paramètre          | Description                                      |
|--------------------|--------------------------------------------------|
| `entity`           | L'entité à restaurer. Ne doit pas être `null`.   |
| `cancellationToken`| Jeton d'annulation optionnel.                   |

**Retourne :** `Task<int>` → Nombre de lignes affectées.

**Exemple :**

```csharp
var deletedProduct = await repository.GetByIdAsync<Product>(productId);
await repository.RestoreAsync(deletedProduct);
```

**Exemple de test unitaire :**

```csharp
[Fact]
public async Task RestoreAsync_ShouldRestoreSoftDeletedEntity()
{
    using var context = GetDbContext(nameof(RestoreAsync_ShouldRestoreSoftDeletedEntity));
    var repo = new Repository<TestDbContext>(context);
    var product = new Product { Name = "TestProduct", IsDeleted = true, DeletedOnUtc = DateTime.UtcNow };
    await context.Products.AddAsync(product);
    await context.SaveChangesAsync();

    var affectedRows = await repo.RestoreAsync(product);

    var dbProduct = await context.Products.FindAsync(product.Id);
    Assert.Equal(1, affectedRows);
    Assert.False(dbProduct.IsDeleted);
    Assert.Null(dbProduct.DeletedOnUtc);
}
```

### 11. `RestoreRangeAsync<TEntity>(IEnumerable<TEntity> entities, CancellationToken cancellationToken = default)`

Restaure une collection d’entités soft-deleted.

**Paramètres :**

| Paramètre          | Description                                      |
|--------------------|--------------------------------------------------|
| `entities`         | La collection d’entités à restaurer.             |
| `cancellationToken`| Jeton d'annulation optionnel.                   |

**Retourne :** `Task<int>` → Nombre de lignes affectées.

**Exemple :**

```csharp
var deletedProducts = await repository.GetListAsync<Product>(p => p.IsDeleted);
await repository.RestoreRangeAsync(deletedProducts);
```

**Exemple de test unitaire :**

```csharp
[Fact]
public async Task RestoreRangeAsync_ShouldRestoreSoftDeletedEntities()
{
    using var context = GetDbContext(nameof(RestoreRangeAsync_ShouldRestoreSoftDeletedEntities));
    var repo = new Repository<TestDbContext>(context);
    var products = new List<Product>
    {
        new Product { Name = "Product1", IsDeleted = true, DeletedOnUtc = DateTime.UtcNow },
        new Product { Name = "Product2", IsDeleted = true, DeletedOnUtc = DateTime.UtcNow }
    };
    await context.Products.AddRangeAsync(products);
    await context.SaveChangesAsync();

    var affectedRows = await repo.RestoreRangeAsync(products);

    var dbProducts = context.Products.ToList();
    Assert.Equal(2, affectedRows);
    Assert.All(dbProducts, p => Assert.False(p.IsDeleted));
    Assert.All(dbProducts, p => Assert.Null(p.DeletedOnUtc));
}
```

### 12. `RestoreByIdAsync<TEntity>(object id, CancellationToken cancellationToken = default)`

Restaure une entité soft-deleted par son ID.

**Paramètres :**

| Paramètre          | Description                                      |
|--------------------|--------------------------------------------------|
| `id`               | La clé primaire de l’entité à restaurer.         |
| `cancellationToken`| Jeton d'annulation optionnel.                   |

**Retourne :** `Task<bool>` → `true` si restaurée, `false` si non trouvée ou déjà active.

**Exemple :**

```csharp
bool restored = await repository.RestoreByIdAsync<Product>(productId);
if (restored) Console.WriteLine("Produit restauré.");
```

**Exemple de test unitaire :**

```csharp
[Fact]
public async Task RestoreByIdAsync_ShouldRestore_WhenEntityIsDeleted()
{
    using var context = GetDbContext(nameof(RestoreByIdAsync_ShouldRestore_WhenEntityIsDeleted));
    var repo = new Repository<TestDbContext>(context);
    var product = new Product { Name = "TestProduct", IsDeleted = true, DeletedOnUtc = DateTime.UtcNow };
    await context.Products.AddAsync(product);
    await context.SaveChangesAsync();

    var result = await repo.RestoreByIdAsync<Product>(product.Id);

    Assert.True(result);
    var dbProduct = await context.Products.FindAsync(product.Id);
    Assert.False(dbProduct.IsDeleted);
    Assert.Null(dbProduct.DeletedOnUtc);
}
```

### 13. `TryRestoreAsync<TEntity>(TEntity entity, CancellationToken cancellationToken = default)`

Tente de restaurer une entité sans lever d’exception.

**Paramètres :**

| Paramètre          | Description                                      |
|--------------------|--------------------------------------------------|
| `entity`           | L'entité à restaurer. Ne doit pas être `null`.   |
| `cancellationToken`| Jeton d'annulation optionnel.                   |

**Retourne :** `Task<bool>` → `true` si succès, `false` en cas d’erreur.

**Exemple :**

```csharp
var product = await repository.GetByIdAsync<Product>(productId);
bool success = await repository.TryRestoreAsync(product);
if (!success) Console.WriteLine("Échec de restauration du produit.");
```

**Exemple de test unitaire :**

```csharp
[Fact]
public async Task TryRestoreAsync_ShouldReturnTrue_OnSuccess()
{
    using var context = GetDbContext(nameof(TryRestoreAsync_ShouldReturnTrue_OnSuccess));
    var repo = new Repository<TestDbContext>(context);
    var product = new Product { Name = "TestProduct", IsDeleted = true, DeletedOnUtc = DateTime.UtcNow };
    await context.Products.AddAsync(product);
    await context.SaveChangesAsync();

    var result = await repo.TryRestoreAsync(product);

    Assert.True(result);
    var dbProduct = await context.Products.FindAsync(product.Id);
    Assert.False(dbProduct.IsDeleted);
    Assert.Null(dbProduct.DeletedOnUtc);
}
```

### 14. `DeleteRangeByConditionAsync<TEntity>(Expression<Func<TEntity, bool>> predicate, CancellationToken cancellationToken = default)`

Soft delete toutes les entités correspondant à une condition.

**Paramètres :**

| Paramètre          | Description                                      |
|--------------------|--------------------------------------------------|
| `predicate`        | La condition pour identifier les entités à supprimer. |
| `cancellationToken`| Jeton d'annulation optionnel.                   |

**Retourne :** `Task<int>` → Nombre de lignes affectées.

**Exemple :**

```csharp
int count = await repository.DeleteRangeByConditionAsync<User>(
    u => u.LastLogin < DateTime.UtcNow.AddYears(-2)
);
Console.WriteLine($"{count} utilisateurs marqués comme supprimés.");
```

**Exemple de test unitaire :**

```csharp
[Fact]
public async Task DeleteRangeByConditionAsync_ShouldSoftDeleteMatchingEntities()
{
    using var context = GetDbContext(nameof(DeleteRangeByConditionAsync_ShouldSoftDeleteMatchingEntities));
    var repo = new Repository<TestDbContext>(context);
    var products = new List<Product>
    {
        new Product { Name = "OldProduct", CreatedOnUtc = DateTime.UtcNow.AddYears(-3) },
        new Product { Name = "NewProduct", CreatedOnUtc = DateTime.UtcNow }
    };
    await repo.InsertRangeAsync(products);

    var deletedCount = await repo.DeleteRangeByConditionAsync<Product>(
        p => p.CreatedOnUtc < DateTime.UtcNow.AddYears(-1));

    Assert.Equal(1, deletedCount);
    Assert.True(context.Products.First(p => p.Name == "OldProduct").IsDeleted);
    Assert.False(context.Products.First(p => p.Name == "NewProduct").IsDeleted);
}
```

---

## 🧹 Méthodes de Maintenance

### 15. `PurgeSoftDeletedAsync<TEntity>(DateTime threshold, CancellationToken cancellationToken = default)`

Supprime physiquement les entités soft-deleted plus anciennes qu’un seuil.

**Paramètres :**

| Paramètre          | Description                                      |
|--------------------|--------------------------------------------------|
| `threshold`        | La date limite pour purger les entités supprimées. |
| `cancellationToken`| Jeton d'annulation optionnel.                   |

**Retourne :** `Task<int>` → Nombre de lignes supprimées.

**Exemple :**

```csharp
await repository.PurgeSoftDeletedAsync<Order>(DateTime.UtcNow.AddMonths(-6));
```

**Exemple de test unitaire :**

```csharp
[Fact]
public async Task PurgeSoftDeletedAsync_ShouldHardDeleteOldSoftDeletedEntities()
{
    using var context = GetDbContext(nameof(PurgeSoftDeletedAsync_ShouldHardDeleteOldSoftDeletedEntities));
    var repo = new Repository<TestDbContext>(context);
    var products = new List<Product>
    {
        new Product { Name = "OldProduct", IsDeleted = true, DeletedOnUtc = DateTime.UtcNow.AddYears(-1) },
        new Product { Name = "RecentProduct", IsDeleted = true, DeletedOnUtc = DateTime.UtcNow }
    };
    await context.Products.AddRangeAsync(products);
    await context.SaveChangesAsync();

    var purgedCount = await repo.PurgeSoftDeletedAsync<Product>(DateTime.UtcNow.AddMonths(-6));

    Assert.Equal(1, purgedCount);
    Assert.Equal(1, context.Products.Count());
    Assert.Contains(context.Products, p => p.Name == "RecentProduct");
}
```

### 16. `DeleteAndReturnAsync<TEntity>(object id, CancellationToken cancellationToken = default)`

Charge, soft-delete, et retourne l’entité avant suppression.

**Paramètres :**

| Paramètre          | Description                                      |
|--------------------|--------------------------------------------------|
| `id`               | La clé primaire de l’entité à supprimer.         |
| `cancellationToken`| Jeton d'annulation optionnel.                   |

**Retourne :** `Task<TEntity?>` → L’entité supprimée, ou `null` si non trouvée.

**Exemple :**

```csharp
var deletedOrder = await repository.DeleteAndReturnAsync<Order>(orderId);
if (deletedOrder != null)
    Console.WriteLine($"Commande {deletedOrder.Id} supprimée.");
```

**Exemple de test unitaire :**

```csharp
[Fact]
public async Task DeleteAndReturnAsync_ShouldSoftDeleteAndReturnEntity()
{
    using var context = GetDbContext(nameof(DeleteAndReturnAsync_ShouldSoftDeleteAndReturnEntity));
    var repo = new Repository<TestDbContext>(context);
    var product = new Product { Name = "TestProduct" };
    await repo.InsertAsync(product);

    var deletedProduct = await repo.DeleteAndReturnAsync<Product>(product.Id);

    Assert.NotNull(deletedProduct);
    Assert.True(deletedProduct.IsDeleted);
    var dbProduct = await context.Products.FindAsync(product.Id);
    Assert.True(dbProduct.IsDeleted);
}
```

---

## 📌 Bonnes Pratiques

- ✅ Préférer `DeleteAsync` à `Remove` + `SaveChanges` → Moins d’oubli, code plus clair.
- ✅ Utiliser `DeleteIfExistsAsync` dans les APIs REST → Évite de vérifier l’existence manuellement.
- ✅ `TryDeleteAsync` pour les opérations groupées → Robustesse maximale.
- ✅ Éviter `HardDeleteAsync` sauf cas justifiés → Conformité RGPD, audit, historique.
- ✅ `DeleteFromQueryAsync` pour les grosses suppressions → Performances optimales.
- ✅ Toujours utiliser `CancellationToken` → Contrôle des timeouts et annulation propre.
- ✅ Logguer les `RestoreAsync` → Tracer qui restaure quoi et quand.
- ✅ Encapsuler dans une transaction si plusieurs suppressions → Garantit l’atomicité.
- ✅ Ajouter des tests unitaires pour chaque méthode → Vérifie le comportement attendu (voir exemples ci-dessus).
- ✅ Former l’équipe sur la différence soft/hard delete → Évite les erreurs critiques.