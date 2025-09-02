# 🗑️ Méthodes de Suppression dans le Repository

Cette page décrit les méthodes disponibles dans `DeleteRepository` pour
supprimer des entités de la base de données.
Le repository prend en charge à la fois **le soft delete** (marquer
comme supprimé) et **le hard delete** (suppression physique), selon la
configuration.

> ⚠️ **Soft Delete activé par défaut** :\
> Les méthodes `Remove` et `DeleteAsync` mettent `IsDeleted = true` et
> `DeletedOnUtc = now` au lieu de supprimer physiquement l'entité.

------------------------------------------------------------------------

## 🔧 Méthodes disponibles

### 1. `Remove<TEntity>(TEntity entity)`

Supprime de manière **synchronisée** une entité du contexte (**soft
delete**).

#### Paramètres
| Paramètre  |   Description|
| ------------ | ------------ |
|   `entity`   |   L'entité à supprimer. Ne doit pas être `null`.|

 

#### Exceptions
| Exception  |   Condition|
| ------------ | ------------ |
|   `ArgumentNullException`   |    ``   Lancée si `entity` est `null`.|

#### Exemple

``` csharp
var product = await repository.GetByIdAsync<Product>(productId);
repository.Remove(product);
await repository.SaveChangesAsync();
```

------------------------------------------------------------------------

### 2. `Remove<TEntity>(IEnumerable<TEntity> entities)`

Supprime de manière **synchronisée** une collection d'entités (**soft
delete**).

#### Paramètres
 
| Paramètre  |Description   |
| ------------ | ------------ |
|   `entities`   |  La collection d'entités à supprimer. Ne doit pas être `null`. |
#### Exceptions
| Exception  |Condition   |
| ------------ | ------------ |
| `ArgumentNullException`   |      Lancée si `entities` est `null`. |
 

#### Exemple

``` csharp
var products = await repository.GetListAsync<Product>(p => p.CategoryId == 5);
repository.Remove(products);
await repository.SaveChangesAsync();
```

------------------------------------------------------------------------

### 3. `DeleteAsync<TEntity>(TEntity entity, CancellationToken = default)`

Supprime de manière **asynchrone** une entité et enregistre les
modifications (**soft delete**).

#### Paramètres
| Paramètre  |  Description |
| ------------ | ------------ |
|  `entities`   |  Collection d'entités à supprimer. Ne doit pas être `null`. |
|   `cancellationToken`   |  Jeton d'annulation optionnel. |
 

#### Retourne

`Task<int>` → Le nombre d'entités affectées (généralement 1).

#### Exceptions

  Exception                 Condition
  ------------------------- --------------------------------
  `ArgumentNullException`   Lancée si `entity` est `null`.

#### Exemple

``` csharp
var product = await repository.GetByIdAsync<Product>(productId);
await repository.DeleteAsync(product);
```

------------------------------------------------------------------------

### 4. `DeleteAsync<TEntity>(IEnumerable<TEntity> entities, CancellationToken = default)`

Supprime de manière **asynchrone** une collection d'entités et
enregistre les modifications (**soft delete**).

#### Paramètres
| Paramètre  |  Description |
| ------------ | ------------ |
|  `entities`   |  Collection d'entités à supprimer. Ne doit pas être `null`. |
|   `cancellationToken`   |  Jeton d'annulation optionnel. |

 

#### Retourne

`Task<int>` → Le nombre d'entités affectées.

#### Exceptions
| Exception  |  Condition |
| ------------ | ------------ |
|   `ArgumentNullException`     |  Lancée si `entities` est `null`. |
 
#### Exemple

``` csharp
var products = await repository.GetListAsync<Product>(p => p.IsObsolete);
await repository.DeleteAsync(products);
```

------------------------------------------------------------------------

## 🚀 Méthodes avancées (recommandées)

### 5. `DeleteIfExistsAsync<TEntity>(TEntity entity, CancellationToken = default)`

Supprime une entité seulement si elle existe (**soft delete**).

#### Retourne

`Task<bool>` → `true` si l'entité a été trouvée et supprimée, `false`
sinon.

#### Exemple

``` csharp
bool deleted = await repository.DeleteIfExistsAsync<Product>(product);
if (deleted) Console.WriteLine("Produit supprimé.");
```

------------------------------------------------------------------------

### 6. `TryDeleteAsync<TEntity>(TEntity entity, CancellationToken = default)`

Tente de supprimer une entité sans lever d'exception (**soft delete**).

#### Retourne

`Task<bool>` → `true` si la suppression a réussi, `false` en cas
d'erreur.

#### Utilité

Idéal pour les **batchs** ou les **importations**.

#### Exemple

``` csharp
bool success = await repository.TryDeleteAsync(product);
if (!success) Log("Échec de suppression");
```

------------------------------------------------------------------------

### 7. `HardDeleteAsync<TEntity>(TEntity entity, CancellationToken = default)`

Supprime **physiquement** l'entité (**hard delete**), en contournant le
soft delete.

> ⚠️ **Attention** : Utilisez avec précaution --- la suppression est
> **irréversible**.

#### Exemple

``` csharp
await repository.HardDeleteAsync(permanentProduct);
```

------------------------------------------------------------------------

### 8. `DeleteFromQueryAsync<TEntity>(Expression<Func<TEntity, bool>> predicate)`

Supprime sans chargement en mémoire toutes les entités correspondant à
la condition (EF Core 7+).

#### Performances

Très efficace pour les **grosses suppressions**.

#### Exemple

``` csharp
await repository.DeleteFromQueryAsync<User>(
    u => u.IsDeleted && u.LastLogin < DateTime.UtcNow.AddMonths(-6)
);
```
---

## ♻️ Méthodes de restauration et suppression conditionnelle

### 9. `RestoreAsync<TEntity>(TEntity entity, CancellationToken = default)`
Restaure une entité supprimée logiquement en remettant `IsDeleted = false` et en réinitialisant `DeletedOnUtc`.

#### Paramètres
| Paramètre           | Description |
|---------------------|-------------|
| `entity`            | L'entité à restaurer. Ne doit pas être `null`. |
| `cancellationToken` | Jeton d'annulation optionnel. |

#### Retourne
`Task<int>` → Le nombre de lignes affectées (0 si l'entité n'était pas supprimée).

#### Exceptions
| Exception              | Condition                   |
|------------------------|-----------------------------|
| `ArgumentNullException` | Lancée si `entity` est `null`. |

#### Exemple
```csharp
var product = await repository.GetByIdAsync<Product>(productId);
await repository.RestoreAsync(product);
```

### 10. `DeleteRangeByConditionAsync<TEntity>(Expression<Func<TEntity, bool>> predicate, CancellationToken = default)`
Supprime logiquement (**soft delete**) toutes les entités correspondant à une condition donnée.

#### Paramètres
| Paramètre           | Description |
|---------------------|-------------|
| `predicate`         | Condition de filtrage (ex. `x => x.CreatedOnUtc < threshold`). |
| `cancellationToken` | Jeton d'annulation optionnel. |

#### Retourne
`Task<int>` → Le nombre d'entités marquées comme supprimées.

#### Exemple
```csharp
int count = await repository.DeleteRangeByConditionAsync<User>(
    u => u.LastLogin < DateTime.UtcNow.AddYears(-2)
);
Console.WriteLine($"{count} utilisateurs supprimés.");
```
------------------------------------------------------------------------

## 📌 Bonnes pratiques 

✅ **Utiliser `DeleteAsync` plutôt que `Remove + SaveChanges`**  
→ Code plus clair, moins d’erreurs liées à l’oubli du `SaveChangesAsync`.

✅ **Privilégier `DeleteIfExistsAsync` pour éviter les erreurs 404**  
→ Idéal dans les APIs REST, permet de supprimer sans vérifier l’existence au préalable.

✅ **Utiliser `TryDeleteAsync` pour les opérations groupées**  
→ Rend le code plus robuste lors d’imports massifs ou de traitements batch.

✅ **Éviter `HardDeleteAsync` sauf cas exceptionnels**  
→ Préserve l’historique et l’audit (ex. RGPD, conformité).

✅ **Préférer `DeleteFromQueryAsync` ou `DeleteRangeByConditionAsync` pour les gros volumes**  
→ Ces méthodes évitent de charger inutilement les entités en mémoire, ce qui améliore considérablement les performances.

✅ **Toujours passer un `CancellationToken`** dans les méthodes asynchrones  
→ Meilleure gestion des annulations et timeouts, surtout dans les APIs ou services long-running.

✅ **Combiner `RestoreAsync` avec une stratégie de logs/audit**  
→ Important pour retracer les restaurations (qui a restauré quoi, et quand).

✅ **Centraliser la logique de suppression** dans le Repository  
→ Évite que des appels directs à `DbContext.Remove` cassent la convention de soft delete.

✅ **Utiliser des transactions (`TransactionScope` ou `BeginTransaction`)** pour les suppressions critiques  
→ Garantit que plusieurs suppressions soient atomiques (toutes réussies ou toutes annulées).

✅ **Documenter et former l’équipe**  
→ S’assurer que tous les développeurs comprennent la différence entre *soft delete* et *hard delete* et savent quand utiliser chaque méthode.

