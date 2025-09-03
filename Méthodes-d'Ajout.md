 
# ➕ Méthodes d'Ajout dans le Repository

Cette page documente les méthodes d'insertion disponibles dans le repository générique basé sur Entity Framework Core. Ces méthodes permettent d'ajouter des entités dans la base de données de manière efficace, avec prise en charge des fonctionnalités avancées et des bonnes pratiques.

## Fonctionnalités prises en charge
- ✅ Ajout synchrone et asynchrone
- ✅ Ajout par lot (bulk) avec optimisation
- ✅ Retour des clés primaires générées
- ✅ Gestion des erreurs (ex: doublons, contraintes)
- ✅ Intégration avec `BaseEntity` (gestion automatique de `Id`, `CreatedOnUtc`, `IsDeleted`)
- ✅ Traçabilité via audit (`InsertWithAuditAsync`)
- ✅ Insertion par lots découpés (`InsertManyAsync`)
- ✅ Insertion avec relations (`InsertGraphAsync`)
- ✅ Gestion transactionnelle (`InsertWithTransactionAsync`)

> ⚠️ **Soft delete** : Les entités ajoutées ont automatiquement `IsDeleted = false`.
>
> ⚠️ **Propriétés automatiques** : Pour les entités dérivant de `BaseEntity`, `CreatedOnUtc` est défini à `DateTime.UtcNow` et `Id` est généré automatiquement (si applicable).

---

## 🛠️ Méthodes d'Insertion

### 1. `InsertAsync<TEntity>(TEntity entity, CancellationToken = default)`
Ajoute et sauvegarde immédiatement une entité unique. Idéal pour des insertions simples dans des APIs REST ou des opérations unitaires.

**Paramètres :**
| Paramètre            | Description                                      |
|----------------------|--------------------------------------------------|
| `entity`             | L'entité à ajouter (doit dériver de `BaseEntity`). |
| `cancellationToken`  | Jeton d'annulation pour les opérations asynchrones. |

**Retourne :**
- `Task<object[]>` : Tableau des valeurs de la clé primaire générée (ex: `Id`).

**Exceptions :**
- `ArgumentNullException` si `entity` est null.
- `DbUpdateException` en cas d'erreur de base de données (ex: violation de contrainte unique).

**Exemple simple :**
```csharp
var product = new Product { Name = "Produit Sauvé", Price = 50.0 };
var keys = await repository.InsertAsync(product);
Console.WriteLine($"ID généré : {keys[0]}");
```

**Exemple avec vérification des propriétés :**
```csharp
var customer = new Customer { Name = "Ahmed" };
var keys = await repository.InsertAsync(customer);
Assert.NotEqual(default(DateTime), customer.CreatedOnUtc); // Vérifie que CreatedOnUtc est défini
Console.WriteLine($"ID : {keys[0]}, Créé le : {customer.CreatedOnUtc}");
```

**Test unitaire :**
```csharp
[Fact]
public async Task InsertAsync_ShouldAddEntity_AndSetCreatedOnUtc()
{
    using var context = GetDbContext(nameof(InsertAsync_ShouldAddEntity_AndSetCreatedOnUtc));
    var repo = new Repository<TestDbContext>(context);
    var customer = new Customer { Name = "Ahmed" };
    var keys = await repo.InsertAsync(customer);
    Assert.NotNull(keys);
    Assert.Single(keys);
    Assert.Equal(1, context.Customers.Count());
    Assert.NotEqual(default(DateTime), customer.CreatedOnUtc);
    Assert.Equal(customer.Id, keys[0]);
}
```

---

### 2. `InsertRangeAsync<TEntity>(IEnumerable<TEntity> entities, CancellationToken = default)`
Ajoute et sauvegarde immédiatement une collection d'entités. Convient pour des insertions par lot de taille modérée.

**Paramètres :**
| Paramètre            | Description                                      |
|----------------------|--------------------------------------------------|
| `entities`           | Collection d'entités à ajouter.                   |
| `cancellationToken`  | Jeton d'annulation optionnel.                    |

**Retourne :**
- `Task` : Pas de valeur retournée, mais les entités sont persistées.

**Exceptions :**
- `ArgumentNullException` si `entities` est null ou vide.
- `DbUpdateException` en cas d'erreur de base de données.

**Exemple simple :**
```csharp
var products = new List<Product>
{
    new Product { Name = "Produit1", Price = 10.0 },
    new Product { Name = "Produit2", Price = 20.0 }
};
await repository.InsertRangeAsync(products);
```

**Exemple avec gestion d'erreurs :**
```csharp
try
{
    await repository.InsertRangeAsync(products);
    Console.WriteLine("Insertion réussie pour tous les produits.");
}
catch (DbUpdateException ex)
{
    Console.WriteLine($"Erreur lors de l'insertion : {ex.Message}");
}
```

**Test unitaire :**
```csharp
[Fact]
public async Task InsertRangeAsync_ShouldAddEntities_AndSetCreatedOnUtc()
{
    using var context = GetDbContext(nameof(InsertRangeAsync_ShouldAddEntities_AndSetCreatedOnUtc));
    var repo = new Repository<TestDbContext>(context);
    var customers = new List<Customer>
    {
        new Customer { Name = "Ali" },
        new Customer { Name = "Mouna" }
    };
    await repo.InsertRangeAsync(customers);
    Assert.Equal(2, context.Customers.Count());
    Assert.All(customers, c => Assert.NotEqual(default(DateTime), c.CreatedOnUtc));
}
```

---

### 3. `InsertAndReturnAsync<TEntity>(TEntity entity, CancellationToken = default)`
Ajoute une entité et retourne l'entité insérée avec ses propriétés générées (ex: `Id`).

**Paramètres :**
| Paramètre            | Description                                      |
|----------------------|--------------------------------------------------|
| `entity`             | L'entité à ajouter.                              |
| `cancellationToken`  | Jeton d'annulation optionnel.                    |

**Retourne :**
- `Task<TEntity>` : L'entité insérée avec ses propriétés mises à jour.

**Exemple :**
```csharp
var customer = new Customer { Name = "Mouna" };
var insertedCustomer = await repository.InsertAndReturnAsync(customer);
Console.WriteLine($"ID généré : {insertedCustomer.Id}");
```

**Test unitaire :**
```csharp
[Fact]
public async Task InsertAndReturnAsync_ShouldInsertAndReturnEntity_WithGeneratedId()
{
    using var context = GetDbContext(nameof(InsertAndReturnAsync_ShouldInsertAndReturnEntity_WithGeneratedId));
    var repo = new Repository<TestDbContext>(context);
    var customer = new Customer { Name = "Test" };
    var returned = await repo.InsertAndReturnAsync(customer);
    Assert.Equal(customer, returned);
    Assert.NotEqual(default(Guid), returned.Id);
    Assert.Equal(1, context.Customers.Count());
}
```

---

### 4. `InsertIfNotExistsAsync<TEntity>(Expression<Func<TEntity, bool>> condition, TEntity entity, CancellationToken = default)`
Ajoute une entité seulement si elle n’existe pas déjà selon une condition (predicate). Retourne `true` si l'insertion a eu lieu, `false` sinon.

**Paramètres :**
| Paramètre            | Description                                      |
|----------------------|--------------------------------------------------|
| `condition`          | Expression LINQ pour vérifier l'existence.        |
| `entity`             | L'entité à ajouter.                              |
| `cancellationToken`  | Jeton d'annulation optionnel.                    |

**Retourne :**
- `Task<bool>` : `true` si l'entité est insérée, `false` si elle existe déjà.

**Exemple simple :**
```csharp
var inserted = await repository.InsertIfNotExistsAsync<Product>(
    p => p.Name == "Produit Unique",
    new Product { Name = "Produit Unique", Price = 100 }
);
if (inserted) Console.WriteLine("Produit ajouté avec succès.");
else Console.WriteLine("Produit existe déjà.");
```

**Exemple avec condition composite :**
```csharp
await repository.InsertIfNotExistsAsync<Customer>(
    c => c.Name == "Ahmed" && c.Email == "ahmed@example.com",
    new Customer { Name = "Ahmed", Email = "ahmed@example.com" }
);
```

**Test unitaire :**
```csharp
[Fact]
public async Task InsertIfNotExistsAsync_ShouldInsert_WhenNotExists()
{
    using var context = GetDbContext(nameof(InsertIfNotExistsAsync_ShouldInsert_WhenNotExists));
    var repo = new Repository<TestDbContext>(context);
    var customer = new Customer { Name = "Fatma" };
    var inserted = await repo.InsertIfNotExistsAsync(c => c.Name == "Fatma", customer);
    Assert.True(inserted);
    Assert.Equal(1, context.Customers.Count());
}

[Fact]
public async Task InsertIfNotExistsAsync_ShouldNotInsert_WhenExists()
{
    using var context = GetDbContext(nameof(InsertIfNotExistsAsync_ShouldNotInsert_WhenExists));
    var repo = new Repository<TestDbContext>(context);
    var customer = new Customer { Name = "Samir" };
    await repo.InsertAsync(customer);
    var duplicate = new Customer { Name = "Samir" };
    var inserted = await repo.InsertIfNotExistsAsync(c => c.Name == "Samir", duplicate);
    Assert.False(inserted);
    Assert.Equal(1, context.Customers.Count());
}
```

---

### 5. `TryInsertAsync<TEntity>(TEntity entity, CancellationToken = default)`
Tente d'ajouter une entité sans lever d’exception. Capture les `DbUpdateException` et retourne `false` en cas d'échec (ex: doublon).

**Paramètres :**
| Paramètre            | Description                                      |
|----------------------|--------------------------------------------------|
| `entity`             | L'entité à ajouter.                              |
| `cancellationToken`  | Jeton d'annulation optionnel.                    |

**Retourne :**
- `Task<bool>` : `true` si succès, `false` sinon.

**Exemple :**
```csharp
var product = new Product { Name = "Produit Doublon" };
bool success = await repository.TryInsertAsync(product);
if (!success) Console.WriteLine("Échec d'ajout, probablement un doublon.");
```

**Test unitaire :**
```csharp
[Fact]
public async Task TryInsertAsync_ShouldReturnTrue_OnSuccess()
{
    using var context = GetDbContext(nameof(TryInsertAsync_ShouldReturnTrue_OnSuccess));
    var repo = new Repository<TestDbContext>(context);
    var customer = new Customer { Name = "TrySuccess" };
    var success = await repo.TryInsertAsync(customer);
    Assert.True(success);
    Assert.Equal(1, context.Customers.Count());
}
```

> **Note** : Pour tester les échecs (ex: doublons), utilisez un provider comme SQLite ou SQL Server, car InMemory ne supporte pas les contraintes uniques.

---

### 6. `UpsertAsync<TEntity>(Expression<Func<TEntity, bool>> predicate, TEntity entity, CancellationToken = default)`
Ajoute ou met à jour une entité selon qu’elle existe ou non (basé sur le predicate).

**Paramètres :**
| Paramètre            | Description                                      |
|----------------------|--------------------------------------------------|
| `predicate`          | Condition pour vérifier l'existence.              |
| `entity`             | L'entité à insérer ou mettre à jour.             |
| `cancellationToken`  | Jeton d'annulation optionnel.                    |

**Exemple insertion :**
```csharp
await repository.UpsertAsync<Customer>(
    c => c.Email == "client@example.com",
    new Customer { Name = "Client", Email = "client@example.com" }
);
```

**Exemple mise à jour :**
```csharp
var existingCustomer = new Customer { Id = 1, Name = "Client Updated", Email = "client@example.com" };
await repository.UpsertAsync<Customer>(
    c => c.Email == "client@example.com",
    existingCustomer
);
```

**Test unitaire :**
```csharp
[Fact]
public async Task UpsertAsync_ShouldInsert_WhenNotExists()
{
    using var context = GetDbContext(nameof(UpsertAsync_ShouldInsert_WhenNotExists));
    var repo = new Repository<TestDbContext>(context);
    var customer = new Customer { Name = "Houssem" };
    await repo.UpsertAsync(c => c.Name == "Houssem", customer);
    Assert.Equal(1, context.Customers.Count());
}

[Fact]
public async Task UpsertAsync_ShouldUpdate_WhenExists()
{
    using var context = GetDbContext(nameof(UpsertAsync_ShouldUpdate_WhenExists));
    var repo = new Repository<TestDbContext>(context);
    var customer = new Customer { Name = "Yassine" };
    await repo.InsertAsync(customer);
    customer.Name = "Yassine Updated";
    await repo.UpsertAsync(c => c.Id == customer.Id, customer);
    Assert.Equal("Yassine Updated", context.Customers.First().Name);
}
```

---

### 7. `InsertGraphAsync<TEntity>(TEntity entity, CancellationToken = default)`
Ajoute une entité avec ses relations (graph complet, incluant collections et références).

**Paramètres :**
| Paramètre            | Description                                      |
|----------------------|--------------------------------------------------|
| `entity`             | L'entité racine avec relations.                  |
| `cancellationToken`  | Jeton d'annulation optionnel.                    |

**Exemple :**
```csharp
var customer = new Customer
{
    Name = "Amira",
    Orders = new List<Order>
    {
        new Order { Description = "Order1" },
        new Order { Description = "Order2" }
    }
};
await repository.InsertGraphAsync(customer);
// Les orders sont insérés avec CustomerId lié automatiquement
```

**Test unitaire :**
```csharp
[Fact]
public async Task InsertGraphAsync_ShouldInsertWithRelations_AndLinkForeignKeys()
{
    using var context = GetDbContext(nameof(InsertGraphAsync_ShouldInsertWithRelations_AndLinkForeignKeys));
    var repo = new Repository<TestDbContext>(context);
    var customer = new Customer
    {
        Name = "Amira",
        Orders = new List<Order>
        {
            new Order { Description = "Order1" },
            new Order { Description = "Order2" }
        }
    };
    await repo.InsertGraphAsync(customer);
    Assert.Equal(1, context.Customers.Count());
    Assert.Equal(2, context.Orders.Count());
    Assert.All(context.Orders, o => Assert.Equal(customer.Id, o.CustomerId));
}
```

---

### 8. `InsertWithTransactionAsync<TEntity>(IEnumerable<TEntity> entities, CancellationToken = default)`
Ajoute plusieurs entités dans une transaction (tout ou rien). Garantit l'intégrité des données.

> ⚠️ Les transactions ne sont pas supportées par le provider InMemory pour les tests. Utilisez un vrai provider (ex: SQL Server, SQLite).

**Paramètres :**
| Paramètre            | Description                                      |
|----------------------|--------------------------------------------------|
| `entities`           | Collection d'entités à ajouter.                   |
| `cancellationToken`  | Jeton d'annulation optionnel.                    |

**Exemple :**
```csharp
try
{
    await repository.InsertWithTransactionAsync(customers);
    Console.WriteLine("Insertion transactionnelle réussie.");
}
catch (Exception ex)
{
    Console.WriteLine($"Rollback effectué : {ex.Message}");
}
```

**Test unitaire :**
```csharp
[Fact]
public async Task InsertWithTransactionAsync_ShouldInsertAll_OnSuccess()
{
    using var context = GetDbContext(nameof(InsertWithTransactionAsync_ShouldInsertAll_OnSuccess));
    var repo = new Repository<TestDbContext>(context);
    var customers = new List<Customer>
    {
        new Customer { Name = "Karim" },
        new Customer { Name = "Rania" }
    };
    await repo.InsertWithTransactionAsync(customers);
    Assert.Equal(2, context.Customers.Count());
}

[Fact]
public async Task InsertWithTransactionAsync_ShouldRollback_OnFailure()
{
    using var context = GetDbContext(nameof(InsertWithTransactionAsync_ShouldRollback_OnFailure));
    var repo = new Repository<TestDbContext>(context);
    var customers = new List<Customer>
    {
        new Customer { Name = "Valid" },
        null // Entité null pour forcer exception
    };
    await Assert.ThrowsAsync<ArgumentNullException>(async () => await repo.InsertWithTransactionAsync(customers));
    Assert.Equal(0, context.Customers.Count()); // Tout rollback
}
```

---

### 9. `BulkInsertAsync<TEntity>(IEnumerable<TEntity> entities, CancellationToken = default)`
Insère massivement des entités (alias optimisé de `InsertRangeAsync`, pour gros volumes).

> ⚡ Pour des performances optimales sur très gros volumes, envisagez l'intégration avec **EFCore.BulkExtensions**.

**Paramètres :**
| Paramètre            | Description                                      |
|----------------------|--------------------------------------------------|
| `entities`           | Collection d'entités à ajouter.                   |
| `cancellationToken`  | Jeton d'annulation optionnel.                    |

**Exemple :**
```csharp
var products = Enumerable.Range(1, 1000).Select(i => new Product { Name = $"Produit{i}" }).ToList();
await repository.BulkInsertAsync(products);
```

**Test unitaire :**
```csharp
[Fact]
public async Task BulkInsertAsync_ShouldAddEntities_SameAsInsertRange()
{
    using var context = GetDbContext(nameof(BulkInsertAsync_ShouldAddEntities_SameAsInsertRange));
    var repo = new Repository<TestDbContext>(context);
    var customers = new List<Customer>
    {
        new Customer { Name = "Bulk1" },
        new Customer { Name = "Bulk2" }
    };
    await repo.BulkInsertAsync(customers);
    Assert.Equal(2, context.Customers.Count());
}
```

---

### 10. `InsertManyAsync<TEntity>(IEnumerable<TEntity> entities, int batchSize = 500, CancellationToken = default)`
Insère des entités par lots découpés pour éviter les timeouts ou limites sur très grandes collections.

**Paramètres :**
| Paramètre            | Description                                      |
|----------------------|--------------------------------------------------|
| `entities`           | Collection d'entités à ajouter.                   |
| `batchSize`          | Taille du lot (défaut 500).                      |
| `cancellationToken`  | Jeton d'annulation optionnel.                    |

**Exemple :**
```csharp
var largeList = Enumerable.Range(1, 10000).Select(i => new Product { Name = $"Produit{i}" }).ToList();
await repository.InsertManyAsync(largeList, batchSize: 1000); // Insère par lots de 1000
```

**Test unitaire :**
```csharp
[Fact]
public async Task InsertManyAsync_ShouldInsertInBatches()
{
    using var context = GetDbContext(nameof(InsertManyAsync_ShouldInsertInBatches));
    var repo = new Repository<TestDbContext>(context);
    var customers = Enumerable.Range(1, 10).Select(i => new Customer { Name = $"Batch{i}" }).ToList();
    await repo.InsertManyAsync(customers, batchSize: 3);
    Assert.Equal(10, context.Customers.Count());
}
```

---

### 11. `InsertWithAuditAsync<TEntity>(TEntity entity, string userId, CancellationToken = default)`
Ajoute une entité avec traçabilité (crée un `AuditLog` avec action, utilisateur, etc.).

**Paramètres :**
| Paramètre            | Description                                      |
|----------------------|--------------------------------------------------|
| `entity`             | L'entité à ajouter.                              |
| `userId`             | ID ou nom de l'utilisateur effectuant l'action.   |
| `cancellationToken`  | Jeton d'annulation optionnel.                    |

**Retourne :**
- `Task<object[]>` : Tableau des valeurs de la clé primaire générée.

**Exemple :**
```csharp
var product = new Product { Name = "Produit Audité", Price = 99.99 };
var keys = await repository.InsertWithAuditAsync(product, "user123");
Console.WriteLine($"ID généré : {keys[0]}");
```

**Test unitaire :**
```csharp
[Fact]
public async Task InsertWithAuditAsync_ShouldCreateAuditLog_AndInsertEntity()
{
    using var context = GetDbContext(nameof(InsertWithAuditAsync_ShouldCreateAuditLog_AndInsertEntity));
    var repo = new Repository<TestDbContext>(context);
    var customer = new Customer { Name = "Khaled" };
    var keys = await repo.InsertWithAuditAsync(customer, "Admin");
    Assert.NotNull(keys);
    Assert.Equal(1, context.Customers.Count());
    Assert.Equal(1, context.AuditLogs.Count());
    var audit = context.AuditLogs.First();
    Assert.Equal("INSERT", audit.Action);
    Assert.Equal("Customer", audit.EntityName);
    Assert.Equal(customer.Id.ToString(), audit.EntityId);
    Assert.Equal("Admin", audit.UserName);
    Assert.NotEqual(default(DateTime), audit.CreatedOnUtc);
}
```

---

## 📌 Bonnes Pratiques
| Recommandation | Explication |
|----------------|-------------|
| ✅ Utilise `InsertAsync` pour les **APIs REST** simples | Insertion immédiate avec retour de clé primaire. |
| ✅ Utilise `TryInsertAsync` pour les **opérations groupées ou imports** | Robuste contre les erreurs sans exceptions. |
| ✅ Utilise `InsertIfNotExistsAsync` pour éviter les doublons logiques | Vérifie existence avant insertion. |
| ✅ Utilise `UpsertAsync` pour simplifier les insertions conditionnelles | Gère insert/update en une méthode. |
| ✅ Utilise `BulkInsertAsync` ou `InsertManyAsync` pour les gros volumes | Optimisation pour performances et scalabilité. |
| ✅ Utilise `InsertWithTransactionAsync` pour des opérations atomiques | Assure intégrité en cas d'erreur. |
| ✅ Utilise `InsertGraphAsync` pour des entités avec relations | Insère tout le graphe en une passe. |
| ❌ Évite d’utiliser `Add` ou `Insert` sans sauvegarde | Risque d’oublier `SaveChangesAsync`. |
| ✅ Utilise `InsertWithAuditAsync` pour garder un **journal des modifications** | Suivi des actions utilisateur et historique. |
| ✅ Teste avec `CancellationToken` pour des apps réactives | Permet annulation asynchrone. |
| ✅ Vérifie les propriétés automatiques de `BaseEntity` | Comme `CreatedOnUtc` et `IsDeleted`. |

---

## 🔍 Détails Techniques
- **Performances** : Pour >10k entités, utilisez `InsertManyAsync` avec un `batchSize` adapté (ex: SQL Server limite à ~2100 paramètres par requête).
- **Compatibilité** : Toutes les méthodes sont asynchrones et compatibles avec les providers EF Core (SQL Server, PostgreSQL, SQLite, InMemory pour tests).
- **Erreurs courantes** :
  - Oubli d'importer `System.Linq.Expressions` pour les predicates.
  - Oubli de configurer `DbSet<AuditLog>` pour `InsertWithAuditAsync`.
  - Utilisation de InMemory pour tester les transactions ou contraintes uniques (préférez SQLite ou SQL Server).
- **Intégration** :
  - Le repository assume un `DbContext` avec `SaveChangesAsync`.
  - Les entités doivent dériver de `BaseEntity` pour la gestion automatique des propriétés.
- **Tests unitaires** : Les tests utilisent InMemory, mais pour des tests réalistes (ex: contraintes uniques, transactions), passez à SQLite ou un autre provider.

---

## 🧪 Tests Unitaires
Les tests unitaires couvrent toutes les méthodes d'insertion avec des scénarios de succès et d'échec. Voici les points clés testés :
- Insertion d'une entité unique (`InsertAsync`).
- Insertion de collections (`InsertRangeAsync`, `BulkInsertAsync`, `InsertManyAsync`).
- Vérification des propriétés automatiques (`CreatedOnUtc`, `IsDeleted`).
- Gestion des doublons (`InsertIfNotExistsAsync`, `TryInsertAsync`).
- Insertion avec relations (`InsertGraphAsync`).
- Transactions et rollback (`InsertWithTransactionAsync`).
- Audit des insertions (`InsertWithAuditAsync`).

**Exemple de configuration des tests :**
```csharp
public class TestDbContext : DbContext
{
    public TestDbContext(DbContextOptions<TestDbContext> options) : base(options) { }
    public DbSet<Product> Products { get; set; }
    public DbSet<Customer> Customers { get; set; }
    public DbSet<Order> Orders { get; set; }
    public DbSet<AuditLog> AuditLogs { get; set; }

    protected override void OnModelCreating(ModelBuilder modelBuilder)
    {
        modelBuilder.Entity<Order>()
            .HasOne<Customer>()
            .WithMany(c => c.Orders)
            .HasForeignKey(o => o.CustomerId);
    }
}
```
 
 