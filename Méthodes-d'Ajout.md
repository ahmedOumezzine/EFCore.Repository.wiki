# ➕ Méthodes d'Ajout dans le Repository

Cette page décrit les méthodes disponibles dans `AddRepository` pour insérer de nouvelles entités dans la base de données.

Le repository prend en charge :  
- ✅ Ajout synchrone et asynchrone  
- ✅ Ajout par lot (bulk)  
- ✅ Retour des clés primaires  
- ✅ Gestion d'erreurs  
- ✅ Intégration transparente avec `BaseEntity` (gestion automatique de `Id`, `CreatedOnUtc`, etc.)  

> ⚠️ **Soft delete** : Les entités ajoutées ont automatiquement `IsDeleted = false`.

---

## 🛠️ Méthodes de base

### 1. `Add<TEntity>(TEntity entity)`
Ajoute **synchronement** une entité au contexte (sans sauvegarde).

#### Paramètres
| Paramètre | Description |
|-----------|-------------|
| `entity` | L'entité à ajouter. Ne doit pas être `null`. |

#### Exceptions
| Exception | Condition |
|-----------|-----------|
| `ArgumentNullException` | Lancée si `entity` est `null`. |

#### Exemple
```csharp
var product = new Product
{
    Name = "Nouveau Produit",
    Price = 99.99,
    Category = "Électronique"
};

repository.Add(product);
await repository.SaveChangesAsync(); // Sauvegarde obligatoire
```

---

### 2. `AddAsync<TEntity>(TEntity entity, CancellationToken = default)`
Ajoute **asynchrone** une entité au contexte.

#### Paramètres
| Paramètre | Description |
|-----------|-------------|
| `entity` | L'entité à ajouter. |
| `cancellationToken` | Jeton d'annulation optionnel. |

#### Retourne
- `Task` : Opération asynchrone.

#### Exemple
```csharp
var product = new Product { Name = "Produit Asynchrone", Price = 149.99 };
await repository.AddAsync(product);
await repository.SaveChangesAsync();
```

---

### 3. `Add<TEntity>(IEnumerable<TEntity> entities)`
Ajoute **synchronement** une collection d'entités.

#### Paramètres
| Paramètre | Description |
|-----------|-------------|
| `entities` | Collection d'entités à ajouter. Ne doit pas être `null`. |

#### Exceptions
| Exception | Condition |
|-----------|-----------|
| `ArgumentNullException` | Lancée si `entities` est `null`. |

#### Exemple
```csharp
var products = new List<Product>
{
    new Product { Name = "Produit A", Price = 49.99 },
    new Product { Name = "Produit B", Price = 79.99 }
};

repository.Add(products);
await repository.SaveChangesAsync();
```

---

### 4. `AddAsync<TEntity>(IEnumerable<TEntity> entities, CancellationToken = default)`
Ajoute **asynchrone** une collection d'entités.

#### Exemple
```csharp
await repository.AddAsync(products);
await repository.SaveChangesAsync();
```

---

## 🚀 Méthodes avancées

### 5. `AddAndSaveAsync<TEntity>(TEntity entity, CancellationToken = default)`
Ajoute et sauvegarde immédiatement une entité.

#### Retourne
- `Task<object[]>` : Valeurs de la clé primaire (ex: Guid, int).

#### Exemple
```csharp
var product = new Product { Name = "Produit Sauvé", Price = 50.0 };
var keys = await repository.AddAndSaveAsync(product);
Console.WriteLine($"ID généré : {keys[0]}");
```

---

### 6. `AddRangeAndSaveAsync<TEntity>(IEnumerable<TEntity> entities, CancellationToken = default)`
Ajoute et sauvegarde immédiatement une collection d'entités.

#### Exemple
```csharp
await repository.AddRangeAndSaveAsync(products);
```

---

### 7. `TryAddAsync<TEntity>(TEntity entity, CancellationToken = default)`
Tente d'ajouter une entité **sans lever d’exception**.

#### Retourne
- `Task<bool>` : `true` si ajouté, `false` en cas d’erreur.

#### Utilité
Idéal pour les **imports ou batchs**.

#### Exemple
```csharp
bool success = await repository.TryAddAsync(product);
if (!success) Log("Échec d'ajout");
```

---

### 8. `AddIfNotExistsAsync<TEntity>(Expression<Func<TEntity, bool>> condition, TEntity entity, CancellationToken = default)`
Ajoute une entité **seulement si elle n’existe pas déjà**.

#### Exemple
```csharp
await repository.AddIfNotExistsAsync<Product>(
    p => p.Name == "Produit Unique",
    new Product { Name = "Produit Unique", Price = 100 }
);
```

---

### 9. `BulkInsertAsync<TEntity>(IEnumerable<TEntity> entities, CancellationToken = default)`
Insère massivement des entités (similaire à `AddRangeAndSaveAsync`, mais optimisé).

> ⚡ Utilise **EF Core Extensions** (ex: `EFCore.BulkExtensions`) pour de meilleures performances.

#### Exemple
```csharp
await repository.BulkInsertAsync(products);
```

---

### 10. `AddWithAuditAsync<TEntity>(TEntity entity, string userId, CancellationToken = default)`
Ajoute une entité avec **traçabilité** (utilisateur, horodatage).

#### Exemple
```csharp
await repository.AddWithAuditAsync(product, "user123");
```

---

## 📌 Bonnes pratiques

| Recommandation | Explication |
|----------------|-------------|
| ✅ Utilise `AddAndSaveAsync` pour les **APIs REST** | Moins de code, plus clair |
| ✅ Utilise `TryAddAsync` pour les **opérations groupées** | Plus robuste |
| ❌ Évite `Add` sans `SaveChanges` | Risque d’oublier la sauvegarde |
| ✅ Utilise `AddIfNotExistsAsync` | Permet d’éviter les doublons |
| ✅ Utilise `BulkInsertAsync` pour les gros volumes | Gain de performance considérable |
