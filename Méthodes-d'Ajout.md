# ➕ Méthodes d'Ajout dans le Repository

Cette page décrit les méthodes disponibles dans le repository pour insérer de nouvelles entités dans la base de données.

Le repository prend en charge :  
- ✅ Ajout synchrone et asynchrone  
- ✅ Ajout par lot (bulk)  
- ✅ Retour des clés primaires  
- ✅ Gestion d'erreurs  
- ✅ Intégration avec `BaseEntity` (gestion automatique de `Id`, `CreatedOnUtc`, etc.)  
- ✅ Traçabilité via audit (`InsertWithAuditAsync`)  

> ⚠️ **Soft delete** : Les entités ajoutées ont automatiquement `IsDeleted = false`.

---

## 🛠️ Méthodes de base

### 1. `InsertAsync<TEntity>(TEntity entity, CancellationToken = default)`  
Ajoute et sauvegarde **immédiatement** une entité.

**Paramètres :**

| Paramètre | Description |
|-----------|-------------|
| `entity` | L'entité à ajouter. |
| `cancellationToken` | Jeton d'annulation optionnel. |

**Retourne :**  
- `Task<object[]>` : Valeurs de la clé primaire générée.

**Exemple :**
```csharp
var product = new Product { Name = "Produit Sauvé", Price = 50.0 };
var keys = await repository.InsertAsync(product);
Console.WriteLine($"ID généré : {keys[0]}");
```

---

### 2. `InsertRangeAsync<TEntity>(IEnumerable<TEntity> entities, CancellationToken = default)`  
Ajoute et sauvegarde **une collection d'entités**.

**Exemple :**
```csharp
await repository.InsertRangeAsync(products);
```

---

### 3. `InsertIfNotExistsAsync<TEntity>(Expression<Func<TEntity, bool>> condition, TEntity entity, CancellationToken = default)`  
Ajoute une entité **seulement si elle n’existe pas déjà** selon une condition.

**Exemple :**
```csharp
await repository.InsertIfNotExistsAsync<Product>(
    p => p.Name == "Produit Unique",
    new Product { Name = "Produit Unique", Price = 100 }
);
```

---

### 4. `TryInsertAsync<TEntity>(TEntity entity, CancellationToken = default)`  
Tente d'ajouter une entité **sans lever d’exception**.  
- Retourne `true` si l’ajout est réussi, `false` en cas d’erreur (ex: doublon de clé).

**Exemple :**
```csharp
bool success = await repository.TryInsertAsync(product);
if (!success) Log("Échec d'ajout");
```

---

### 5. `UpsertAsync<TEntity>(Expression<Func<TEntity, bool>> predicate, TEntity entity, CancellationToken = default)`  
Ajoute ou met à jour une entité selon qu’elle existe ou non.

**Exemple :**
```csharp
await repository.UpsertAsync<Customer>(
    c => c.Email == "client@example.com",
    new Customer { Name = "Client", Email = "client@example.com" }
);
```

---

### 6. `InsertGraphAsync<TEntity>(TEntity entity, CancellationToken = default)`  
Ajoute une entité **avec ses relations** (graph complet).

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
```

---

### 7. `InsertWithTransactionAsync<TEntity>(IEnumerable<TEntity> entities, CancellationToken = default)`  
Ajoute plusieurs entités dans une **transaction**.  

> ⚠️ Les transactions ne sont pas supportées par le provider InMemory pour les tests.

**Exemple :**
```csharp
await repository.InsertWithTransactionAsync(customers);
```

---

### 8. `BulkInsertAsync<TEntity>(IEnumerable<TEntity> entities, CancellationToken = default)`  
Insère massivement des entités (optimisé pour la performance).  
> ⚡ Utilise **EFCore.BulkExtensions** pour un vrai gain sur de gros volumes.

**Exemple :**
```csharp
await repository.BulkInsertAsync(products);
```

---

### 9. `InsertWithAuditAsync<TEntity>(TEntity entity, string userId, CancellationToken = default)`  
Ajoute une entité **avec traçabilité** (audit : utilisateur, action, horodatage).

**Exemple :**
```csharp
await repository.InsertWithAuditAsync(product, "user123");
```

---

## 📌 Bonnes pratiques

| Recommandation | Explication |
|----------------|-------------|
| ✅ Utilise `InsertAsync` pour les **APIs REST** | Moins de code, insertion immédiate |
| ✅ Utilise `TryInsertAsync` pour les **opérations groupées ou imports** | Plus robuste en cas de doublons |
| ✅ Utilise `InsertIfNotExistsAsync` pour éviter les doublons logiques | Prévention de conflits |
| ✅ Utilise `UpsertAsync` pour simplifier les insertions conditionnelles | Insert ou Update selon existence |
| ✅ Utilise `BulkInsertAsync` pour les gros volumes | Optimisation des performances |
| ❌ Évite d’utiliser `Add` ou `Insert` sans sauvegarde | Risque d’oublier de faire `SaveChanges` |
| ✅ Utilise `InsertWithAuditAsync` pour garder un **journal des modifications** | Suivi des actions utilisateur et historique |

