# 🔁 Méthodes de Mise à Jour dans le Repository

Cette page décrit les méthodes disponibles dans `UpdateRepository` pour mettre à jour des entités dans la base de données.  

Le repository prend en charge :  
- ✅ Mise à jour synchrone et asynchrone  
- ✅ Mise à jour par lot (bulk)  
- ✅ Gestion d'erreurs  
- ✅ Mise à jour conditionnelle  
- ✅ Optimisation des performances  

> ⚠️ **Suivi d’entité** : Par défaut, EF Core suit les entités chargées.  
> Utilise `AsNoTracking()` si tu charges des entités uniquement pour les mettre à jour.

---

## 🔧 Méthodes de base

### 1. `Update<TEntity>(TEntity entity)`
Met à jour **de manière synchrone** une entité dans la base.

#### Paramètres
| Nom | Description |
|-----|-------------|
| `entity` | L'entité à mettre à jour (non `null`). |

#### Exceptions
| Exception | Condition |
|-----------|-----------|
| `ArgumentNullException` | Si `entity` est `null`. |
| `InvalidOperationException` | Si l'entité n’appartient pas au modèle ou si la clé primaire est invalide. |

#### Exemple
```csharp
var product = await repository.GetByIdAsync<Product>(productId);
product.Name = "Produit mis à jour";
repository.Update(product);
await repository.SaveChangesAsync();
```

---

### 2. `Update<TEntity>(IEnumerable<TEntity> entities)`
Met à jour une collection d'entités (synchrone).

#### Paramètres
- `entities` : Collection d'entités à mettre à jour (non `null`).

#### Exemple
```csharp
var products = await repository.GetListAsync<Product>(p => p.CategoryId == 5);
products.ForEach(p => p.Price += 10.0);
repository.Update(products);
await repository.SaveChangesAsync();
```

---

### 3. `UpdateAsync<TEntity>(TEntity entity, CancellationToken = default)`
Met à jour **asynchrone** une entité.

#### Retourne
- `Task<int>` : Nombre d'entités affectées (souvent 1).

#### Exemple
```csharp
var product = await repository.GetByIdAsync<Product>(productId);
product.Price += 20.0;
await repository.UpdateAsync(product);
```

---

### 4. `UpdateAsync<TEntity>(IEnumerable<TEntity> entities, CancellationToken = default)`
Met à jour une collection d'entités (asynchrone).

#### Exemple
```csharp
var products = await repository.GetListAsync<Product>(p => p.IsActive);
products.ForEach(p => p.Price += 5.0);
await repository.UpdateAsync(products);
```

---

## 🚀 Méthodes avancées

### 5. `UpdateIfExistsAsync<TEntity>(TEntity entity, CancellationToken = default)`
Met à jour uniquement si l’entité existe.

- **Retourne** : `Task<bool>` → `true` si mise à jour, `false` sinon.

#### Exemple
```csharp
bool updated = await repository.UpdateIfExistsAsync(product);
if (!updated) Console.WriteLine("Produit non trouvé.");
```

---

### 6. `TryUpdateAsync<TEntity>(TEntity entity, CancellationToken = default)`
Tente une mise à jour **sans lever d’exception**.

- **Retourne** : `Task<bool>` → succès ou échec.  
- **Utilité** : Idéal pour des batchs robustes ou APIs.

#### Exemple
```csharp
bool success = await repository.TryUpdateAsync(product);
if (!success) Log("Échec de mise à jour");
```

---

### 7. `UpdateFromQueryAsync<TEntity>(Expression<Func<TEntity, bool>> predicate, Expression<Func<SetPropertyCalls<TEntity>, SetPropertyCalls<TEntity>>> updateAction)`
Mise à jour **sans charger en mémoire** (EF Core 7+).

- ✅ Très performant  
- ✅ Idéal pour les mises à jour de masse

#### Exemple
```csharp
await repository.UpdateFromQueryAsync<Product>(
    p => p.CategoryId == 3,
    p => p.SetProperty(x => x.Discount, x => x.Discount + 0.1m)
);
```

---

### 8. `UpdateRangeAsync<TEntity>(IEnumerable<TEntity> entities, CancellationToken = default)`
Alias clair de `UpdateAsync(IEnumerable<TEntity>)`.

#### Exemple
```csharp
await repository.UpdateRangeAsync(products);
```

---

### 9. `UpdateAndRefreshAsync<TEntity>(TEntity entity, CancellationToken = default)`
Met à jour **et recharge l’entité** (utile pour récupérer les champs calculés par la BDD).

#### Exemple
```csharp
await repository.UpdateAndRefreshAsync(product);
// product.LastModifiedOnUtc mis à jour par trigger DB
```

---

## 📌 Bonnes pratiques

✅ Préfère **UpdateAsync** plutôt que `Update + SaveChanges` → plus clair et efficace  
✅ Utilise **UpdateFromQueryAsync** pour les mises à jour en masse → évite le chargement mémoire  
✅ Utilise **TryUpdateAsync** pour les batchs → robustesse accrue  
✅ Attention aux entités **non suivies** : appelle `Attach` avant `Update`  
