# ➖ Méthodes de Suppression dans le Repository

Ce repository fournit un ensemble complet de méthodes pour **supprimer, restaurer et purger** des entités, avec prise en charge du **soft delete** par défaut et du **hard delete** quand nécessaire.

> ⚠️ **Soft Delete activé par défaut**  
> Les méthodes comme `DeleteAsync`, `Remove`, etc. ne suppriment pas physiquement l'entité. Elles marquent simplement `IsDeleted = true` et `DeletedOnUtc = DateTime.UtcNow`.

---

## 🧩 Méthodes de Base (Soft Delete)

### 1. `Remove<TEntity>(TEntity entity)`
Marque une entité comme supprimée (**soft delete**) sans sauvegarder immédiatement.

**Paramètres :**
| Paramètre | Description |
|---------|-----------|
| `entity` | L'entité à supprimer. Ne doit pas être `null`. |

**Exceptions :**
| Exception | Condition |
|---------|---------|
| `ArgumentNullException` | Si `entity` est `null`. |

**Exemple :**
```csharp
var product = await repository.GetByIdAsync<Product>(productId);
repository.Remove(product);
await repository.SaveChangesAsync();
```

### 2. `Remove<TEntity>(IEnumerable<TEntity> entities)`
Marque une collection d’entités comme supprimées (soft delete) sans sauvegarder.

**Exemple :**
```csharp
var products = await repository.GetListAsync<Product>(p => p.CategoryId == 5);
repository.Remove(products);
await repository.SaveChangesAsync();
```

### 3. `DeleteAsync<TEntity>(TEntity entity, CancellationToken cancellationToken = default)`
Supprime asynchrone une entité (soft delete) et sauvegarde les modifications.

**Retourne :** `Task<int>` → Nombre de lignes affectées.

**Exemple :**
```csharp
await repository.DeleteAsync(product);
```

### 4. `DeleteAsync<TEntity>(IEnumerable<TEntity> entities, CancellationToken cancellationToken = default)`
Supprime asynchrone une collection d’entités (soft delete) avec sauvegarde.

**Exemple :**
```csharp
var obsoleteProducts = await repository.GetListAsync<Product>(p => p.IsObsolete);
await repository.DeleteAsync(obsoleteProducts);
```

---

## ⚡ Méthodes Avancées (Recommandées)

### 5. `DeleteIfExistsAsync<TEntity>(TEntity entity, CancellationToken cancellationToken = default)`
Ne supprime que si l’entité existe en base.

**Retourne :** `Task<bool>` → true si supprimée, false si non trouvée.

**Exemple :**
```csharp
bool deleted = await repository.DeleteIfExistsAsync(product);
if (deleted) Console.WriteLine("Produit supprimé.");
```

### 6. `TryDeleteAsync<TEntity>(TEntity entity, CancellationToken cancellationToken = default)`
Tente de supprimer sans lever d’exception.

**Retourne :** `Task<bool>` → true si succès, false en cas d’erreur.

**Exemple :**
```csharp
bool success = await repository.TryDeleteAsync(product);
if (!success) Log("Échec de suppression du produit.");
```

### 7. `HardDeleteAsync<TEntity>(TEntity entity, CancellationToken cancellationToken = default)`
Supprime physiquement l’entité (hard delete).

**Exemple :**
```csharp
await repository.HardDeleteAsync(permanentProduct);
```

### 8. `DeleteFromQueryAsync<TEntity>(Expression<Func<TEntity, bool>> predicate)`
Supprime sans charger en mémoire toutes les entités correspondant au prédicat.
> ✅ EF Core 7+ requis
> ✅ Très performant pour les grosses suppressions
> ❌ Ne déclenche pas les événements EF (Change Tracking)

**Exemple :**
```csharp
await repository.DeleteFromQueryAsync<User>(
    u => u.IsDeleted && u.LastLogin < DateTime.UtcNow.AddMonths(-6)
);
```

---

## ♻️ Méthodes de Restauration & Suppression Conditionnelle

### 9. `RestoreAsync<TEntity>(TEntity entity, CancellationToken cancellationToken = default)`
Restaure une entité soft-deleted.

**Retourne :** `Task<int>` → Nombre de lignes affectées.

**Exemple :**
```csharp
await repository.RestoreAsync(deletedProduct);
```

### 10. `DeleteRangeByConditionAsync<TEntity>(Expression<Func<TEntity, bool>> predicate, CancellationToken cancellationToken = default)`
Soft delete toutes les entités correspondant à une condition.

**Exemple :**
```csharp
int count = await repository.DeleteRangeByConditionAsync<User>(
    u => u.LastLogin < DateTime.UtcNow.AddYears(-2)
);
Console.WriteLine($"{count} utilisateurs marqués comme supprimés.");
```

---

## 🧹 Méthodes de Maintenance

### 11. `PurgeSoftDeletedAsync<TEntity>(DateTime threshold, CancellationToken cancellationToken = default)`
Supprime physiquement les entités soft-deleted plus anciennes qu’un seuil.

**Exemple :**
```csharp
await repository.PurgeSoftDeletedAsync<Order>(DateTime.UtcNow.AddMonths(-6));
```

### 12. `DeleteAndReturnAsync<TEntity>(object id, CancellationToken cancellationToken = default)`
Charge, soft-delete, et retourne l’entité avant suppression.

**Retourne :** `Task<TEntity?>` → L’entité supprimée, ou null si non trouvée.

**Exemple :**
```csharp
var deletedOrder = await repository.DeleteAndReturnAsync<Order>(orderId);
if (deletedOrder != null)
    Audit.Log($"Commande {deletedOrder.Id} supprimée par {user}");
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
- ✅ Former l’équipe sur la différence soft/hard delete → Évite les erreurs critiques.

