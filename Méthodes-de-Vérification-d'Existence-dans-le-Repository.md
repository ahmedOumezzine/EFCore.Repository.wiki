# Méthodes de Vérification d'Existence et de Comptage dans le Repository

Ce repository fournit un ensemble de méthodes pour **vérifier l'existence** et **compter** les entités dans la base de données, en tenant compte du **soft delete**. Toutes les entités héritent de `BaseEntity`, ce qui garantit que les vérifications excluent les entités marquées comme supprimées (`IsDeleted = true`) par défaut.

> ⚠️ **Soft Delete pris en compte**  
> Toutes les méthodes de vérification et de comptage excluent automatiquement les entités marquées comme supprimées, sauf pour `IsDeletedAsync` qui vérifie spécifiquement cet état.

---

## 🧩 Méthodes de Vérification d'Existence

### 1. `ExistsByIdAsync<TEntity>(Guid? id, CancellationToken cancellationToken = default)`

Vérifie si une entité avec l'ID `Guid` spécifié existe et n'est pas soft-deleted.

**Paramètres :**

| Paramètre          | Description                                      |
|--------------------|--------------------------------------------------|
| `id`               | L'ID `Guid` de l'entité à vérifier. Peut être `null`. |
| `cancellationToken`| Jeton d'annulation optionnel.                   |

**Retourne :** `Task<bool>` → `true` si l'entité existe et n'est pas supprimée, `false` sinon.

**Exemple :**

```csharp
bool exists = await repository.ExistsByIdAsync<Product>(productId);
if (exists) Console.WriteLine("Produit trouvé.");
```

**Exemple de test unitaire :**

```csharp
[Fact]
public async Task ExistsByIdAsync_Guid_ShouldReturnTrue_WhenEntityExists()
{
    using var context = GetDbContext(nameof(ExistsByIdAsync_Guid_ShouldReturnTrue_WhenEntityExists));
    var repo = new Repository<TestDbContext>(context);
    var product = new Product { Name = "TestProduct" };
    await context.Products.AddAsync(product);
    await context.SaveChangesAsync();

    var exists = await repo.ExistsByIdAsync<Product>(product.Id);

    Assert.True(exists);
}
```

### 2. `ExistsByIdAsync<TEntity>(object keyValue, CancellationToken cancellationToken = default)`

Vérifie si une entité avec la clé primaire spécifiée existe et n'est pas soft-deleted. Supporte tout type de clé primaire (int, Guid, string, etc.).

**Paramètres :**

| Paramètre          | Description                                      |
|--------------------|--------------------------------------------------|
| `keyValue`         | La valeur de la clé primaire. Peut être `null`.  |
| `cancellationToken`| Jeton d'annulation optionnel.                   |

**Retourne :** `Task<bool>` → `true` si l'entité existe et n'est pas supprimée, `false` sinon.

**Exceptions :**

| Exception          | Condition                       |
|--------------------|---------------------------------|
| `ArgumentException`| Si l'entité n'a pas de clé primaire définie. |

**Exemple :**

```csharp
bool exists = await repository.ExistsByIdAsync<Product>(productId);
if (exists) Console.WriteLine("Produit trouvé.");
```

**Exemple de test unitaire :**

```csharp
[Fact]
public async Task ExistsByIdAsync_Object_ShouldReturnTrue_WhenEntityExists()
{
    using var context = GetDbContext(nameof(ExistsByIdAsync_Object_ShouldReturnTrue_WhenEntityExists));
    var repo = new Repository<TestDbContext>(context);
    var product = new Product { Name = "TestProduct" };
    await context.Products.AddAsync(product);
    await context.SaveChangesAsync();

    var exists = await repo.ExistsByIdAsync<Product>(product.Id);

    Assert.True(exists);
}
```

### 3. `ExistsAsync<TEntity>(CancellationToken cancellationToken = default)`

Vérifie si au moins une entité du type spécifié existe et n'est pas soft-deleted.

**Paramètres :**

| Paramètre          | Description                                      |
|--------------------|--------------------------------------------------|
| `cancellationToken`| Jeton d'annulation optionnel.                   |

**Retourne :** `Task<bool>` → `true` si au moins une entité existe, `false` sinon.

**Exemple :**

```csharp
bool anyProducts = await repository.ExistsAsync<Product>();
if (anyProducts) Console.WriteLine("Des produits existent.");
```

**Exemple de test unitaire :**

```csharp
[Fact]
public async Task ExistsAsync_ShouldReturnTrue_WhenAnyEntityExists()
{
    using var context = GetDbContext(nameof(ExistsAsync_ShouldReturnTrue_WhenAnyEntityExists));
    var repo = new Repository<TestDbContext>(context);
    await context.Products.AddAsync(new Product { Name = "Prod1" });
    await context.SaveChangesAsync();

    var exists = await repo.ExistsAsync<Product>();

    Assert.True(exists);
}
```

### 4. `ExistsAsync<TEntity>(Expression<Func<TEntity, bool>> condition, CancellationToken cancellationToken = default)`

Vérifie si une entité correspondant à la condition spécifiée existe et n'est pas soft-deleted.

**Paramètres :**

| Paramètre          | Description                                      |
|--------------------|--------------------------------------------------|
| `condition`        | La condition pour vérifier l’existence (ex. `x => x.Name == "Laptop"`). |
| `cancellationToken`| Jeton d'annulation optionnel.                   |

**Exceptions :**

| Exception               | Condition                       |
|-------------------------|---------------------------------|
| `ArgumentNullException` | Si `condition` est `null`.       |

**Exemple :**

```csharp
bool exists = await repository.ExistsAsync<Product>(p => p.Name == "Laptop");
if (exists) Console.WriteLine("Produit nommé 'Laptop' trouvé.");
```

**Exemple de test unitaire :**

```csharp
[Fact]
public async Task ExistsAsync_WithCondition_ShouldReturnTrue_WhenConditionMatches()
{
    using var context = GetDbContext(nameof(ExistsAsync_WithCondition_ShouldReturnTrue_WhenConditionMatches));
    var repo = new Repository<TestDbContext>(context);
    await context.Products.AddAsync(new Product { Name = "Laptop" });
    await context.SaveChangesAsync();

    var exists = await repo.ExistsAsync<Product>(p => p.Name == "Laptop");

    Assert.True(exists);
}
```

### 5. `ExistsByCompositeKeyAsync<TEntity>(object[] keyValues, CancellationToken cancellationToken = default)`

Vérifie si une entité avec les clés composites spécifiées existe et n'est pas soft-deleted.

**Paramètres :**

| Paramètre          | Description                                      |
|--------------------|--------------------------------------------------|
| `keyValues`        | Tableau des valeurs des clés primaires dans l’ordre. |
| `cancellationToken`| Jeton d'annulation optionnel.                   |

**Retourne :** `Task<bool>` → `true` si l'entité existe et n'est pas supprimée, `false` sinon.

**Exemple :**

```csharp
bool exists = await repository.ExistsByCompositeKeyAsync<User>(new object[] { "tenant1", 123 });
if (exists) Console.WriteLine("Utilisateur trouvé.");
```

**Exemple de test unitaire :**

```csharp
[Fact]
public async Task ExistsByCompositeKeyAsync_ShouldReturnTrue_WhenEntityExists()
{
    using var context = GetDbContext(nameof(ExistsByCompositeKeyAsync_ShouldReturnTrue_WhenEntityExists));
    var repo = new Repository<TestDbContext>(context);
    var product = new Product { Name = "CompositeTest" };
    await context.Products.AddAsync(product);
    await context.SaveChangesAsync();

    var exists = await repo.ExistsByCompositeKeyAsync<Product>(new object[] { product.Id });

    Assert.True(exists);
}
```

### 6. `IsDeletedAsync<TEntity>(TEntity entity, CancellationToken cancellationToken = default)`

Vérifie si une entité est marquée comme soft-deleted.

**Paramètres :**

| Paramètre          | Description                                      |
|--------------------|--------------------------------------------------|
| `entity`           | L'entité à vérifier. Ne doit pas être `null`.    |
| `cancellationToken`| Jeton d'annulation optionnel.                   |

**Retourne :** `Task<bool>` → `true` si l'entité est soft-deleted, `false` sinon.

**Exceptions :**

| Exception               | Condition                       |
|-------------------------|---------------------------------|
| `ArgumentNullException` | Si `entity` est `null`.         |

**Exemple :**

```csharp
var product = await repository.GetByIdAsync<Product>(productId);
bool isDeleted = await repository.IsDeletedAsync(product);
if (isDeleted) Console.WriteLine("Produit supprimé.");
```

**Exemple de test unitaire :**

```csharp
[Fact]
public async Task IsDeletedAsync_ShouldReturnTrue_WhenEntityIsSoftDeleted()
{
    using var context = GetDbContext(nameof(IsDeletedAsync_ShouldReturnTrue_WhenEntityIsSoftDeleted));
    var repo = new Repository<TestDbContext>(context);
    var product = new Product { Name = "TestProduct", IsDeleted = true };
    await context.Products.AddAsync(product);
    await context.SaveChangesAsync();

    var isDeleted = await repo.IsDeletedAsync(product);

    Assert.True(isDeleted);
}
```

---

## 🔢 Méthodes de Comptage

### 7. `CountAsync<TEntity>(CancellationToken cancellationToken = default)`

Compte le nombre d'entités du type spécifié qui ne sont pas soft-deleted.

**Paramètres :**

| Paramètre          | Description                                      |
|--------------------|--------------------------------------------------|
| `cancellationToken`| Jeton d'annulation optionnel.                   |

**Retourne :** `Task<int>` → Nombre d'entités non supprimées.

**Exemple :**

```csharp
int productCount = await repository.CountAsync<Product>();
Console.WriteLine($"Nombre de produits : {productCount}");
```

**Exemple de test unitaire :**

```csharp
[Fact]
public async Task CountAsync_ShouldReturnCorrectNumber()
{
    using var context = GetDbContext(nameof(CountAsync_ShouldReturnCorrectNumber));
    var repo = new Repository<TestDbContext>(context);
    await context.Products.AddRangeAsync(
        new Product { Name = "A" },
        new Product { Name = "B", IsDeleted = true },
        new Product { Name = "C" });
    await context.SaveChangesAsync();

    var count = await repo.CountAsync<Product>();

    Assert.Equal(2, count); // Exclut l'entité supprimée
}
```

### 8. `CountAsync<TEntity>(Expression<Func<TEntity, bool>> condition, CancellationToken cancellationToken = default)`

Compte le nombre d'entités correspondant à la condition spécifiée et non soft-deleted.

**Paramètres :**

| Paramètre          | Description                                      |
|--------------------|--------------------------------------------------|
| `condition`        | La condition pour compter les entités.           |
| `cancellationToken`| Jeton d'annulation optionnel.                   |

**Retourne :** `Task<int>` → Nombre d'entités correspondantes.

**Exceptions :**

| Exception               | Condition                       |
|-------------------------|---------------------------------|
| `ArgumentNullException` | Si `condition` est `null`.       |

**Exemple :**

```csharp
int oldProducts = await repository.CountAsync<Product>(p => p.CreatedOnUtc < DateTime.UtcNow.AddYears(-1));
Console.WriteLine($"Produits anciens : {oldProducts}");
```

**Exemple de test unitaire :**

```csharp
[Fact]
public async Task CountAsync_WithCondition_ShouldReturnCorrectNumber()
{
    using var context = GetDbContext(nameof(CountAsync_WithCondition_ShouldReturnCorrectNumber));
    var repo = new Repository<TestDbContext>(context);
    await context.Products.AddRangeAsync(
        new Product { Name = "Old", CreatedOnUtc = DateTime.UtcNow.AddYears(-2) },
        new Product { Name = "New", CreatedOnUtc = DateTime.UtcNow });
    await context.SaveChangesAsync();

    var count = await repo.CountAsync<Product>(p => p.CreatedOnUtc < DateTime.UtcNow.AddYears(-1));

    Assert.Equal(1, count);
}
```

---

## 📌 Bonnes Pratiques

- ✅ Utiliser `ExistsByIdAsync` pour vérifier l'existence avant une opération (ex. mise à jour ou suppression) → Évite les erreurs inutiles.
- ✅ Préférer `ExistsAsync` avec une condition pour des vérifications complexes → Plus flexible que `ExistsByIdAsync`.
- ✅ Utiliser `ExistsByCompositeKeyAsync` pour les entités avec clés composites → Utile pour les bases de données complexes.
- ✅ Vérifier `IsDeletedAsync` avant de restaurer une entité → Évite les opérations inutiles.
- ✅ Toujours utiliser `CancellationToken` → Permet l'annulation des requêtes longues.
- ✅ Ajouter des tests unitaires pour chaque méthode → Vérifie le comportement attendu (voir exemples ci-dessus).
- ✅ Éviter les requêtes inutiles en utilisant `CountAsync` avec des conditions précises → Optimise les performances.
- ✅ Former l’équipe sur la gestion du soft delete dans les vérifications → Évite les erreurs liées aux entités supprimées.