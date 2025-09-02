# 📋 Méthodes de Récupération de Liste dans le Repository

Cette page décrit les méthodes disponibles dans `GetListAsyncRepository`
pour récupérer des listes d'entités de la base de données.\
Le repository prend en charge : - ✅ Filtrage - ✅ Projection (DTO) - ✅
Pagination - ✅ Inclusion de relations - ✅ Specifications - ✅ Soft
delete (exclut automatiquement les entités supprimées)

> ⚠️ **Respect du soft delete** : Toutes les méthodes excluent les
> entités où `IsDeleted == true`.

------------------------------------------------------------------------

## 🔧 Méthodes disponibles

### 1. `GetListAsync<TEntity>(CancellationToken = default)`

Récupère **toutes les entités actives** du type spécifié.

#### Paramètres
| Paramètre  | Description  |
| ------------ | ------------ |
|`cancellationToken`   |   Jeton d'annulation optionnel. |

 
#### Retourne

-   `Task<List<TEntity>>` : Liste des entités non supprimées.

#### Exemple

``` csharp
var products = await repository.GetListAsync<Product>();
```

------------------------------------------------------------------------

### 2. `GetListAsync<TEntity>(bool asNoTracking, CancellationToken = default)`

Récupère une liste avec ou sans suivi d'entité (**tracking**).

#### Paramètres
|   Paramètre | Description  |
| ------------ | ------------ |
|   `asNoTracking`   |  Si `true`, les entités ne seront pas suivies par le contexte (meilleures performances). |
|   `cancellationToken`    |   Jeton d'annulation optionnel. |
 

#### Exemple

``` csharp
var products = await repository.GetListAsync<Product>(asNoTracking: true);
```

------------------------------------------------------------------------

### 3. `GetListAsync<TEntity>(Func<IQueryable<TEntity>, IIncludableQueryable<TEntity, object>> includes, CancellationToken = default)`

Récupère une liste en chargeant des **relations associées** (ex :
Category, Orders).

#### Paramètres
| Paramètre  |  Description |
| ------------ | ------------ |
|   `includes`    |   Fonction pour spécifier les relations à inclure. |
|   `cancellationToken`   |   Jeton d'annulation optionnel.  |
 

#### Exemple

``` csharp
var products = await repository.GetListAsync<Product>(
    query => query.Include(p => p.Category)
);
```

------------------------------------------------------------------------

### 4. `GetListAsync<TEntity>(Expression<Func<TEntity, bool>> condition, CancellationToken = default)`

Récupère une liste filtrée selon une **condition LINQ**.

#### Paramètres
|  Paramètre | Description  |
| ------------ | ------------ |
|   `condition`  |    Condition LINQ (ex : `p => p.Price > 100`). |
|    `cancellationToken`    | Jeton d'annulation optionnel.  |


#### Exemple

``` csharp
var expensiveProducts = await repository.GetListAsync<Product>(p => p.Price > 100);
```

------------------------------------------------------------------------

### 5. `GetListAsync<TEntity>(Specification<TEntity> specification, CancellationToken = default)`

Récupère une liste en appliquant une **spécification réutilisable**.

#### Paramètres
|  Paramètre | Description  |
| ------------ | ------------ |
|  `specification`    |     Spécification contenant filtres, includes, tri.  |
|  `cancellationToken`     |  Jeton d'annulation optionnel.  |
 

#### Exemple

``` csharp
var spec = new ProductActiveSpecification();
var products = await repository.GetListAsync(spec);
```

------------------------------------------------------------------------

### 6. `GetListAsync<TEntity, TProjectedType>(Expression<Func<TEntity, TProjectedType>> selectExpression, CancellationToken = default)`

Récupère une liste projetée (**DTO**), sans charger toute l'entité.

#### Paramètres
| Paramètre  |  Description |
| ------------ | ------------ |
|   `selectExpression`   |  Projection (ex : `p => new ProductDto { Name = p.Name }`). |
|   `cancellationToken`    |    Jeton d'annulation optionnel. |
 

#### Exceptions
| Exception  |  Condition |
| ------------ | ------------ |
|   `ArgumentNullException`   |    Lancée si `selectExpression` est `null`.  |
 
 


#### Exemple

``` csharp
var dtos = await repository.GetListAsync<Product, ProductDto>(
    p => new ProductDto { Name = p.Name, Price = p.Price }
);
```

------------------------------------------------------------------------

### 7. `GetListAsync<TEntity, TProjectedType>(Expression<Func<TEntity, bool>> condition, Expression<Func<TEntity, TProjectedType>> selectExpression, CancellationToken = default)`

Récupère une liste filtrée et projetée.

#### Paramètres
|  Paramètre |  Description |
| ------------ | ------------ |
| `condition`  |   Condition de filtre. |
|  `selectExpression`   |    Expression de projection.  |
|    `cancellationToken`  |    Jeton d'annulation optionnel.  |
 

#### Exemple

``` csharp
var dtos = await repository.GetListAsync<Product, ProductDto>(
    p => p.Price > 100,
    p => new ProductDto { Name = p.Name, Price = p.Price }
);
```

------------------------------------------------------------------------

### 8. `GetListAsync<TEntity>(PaginationSpecification<TEntity> specification, CancellationToken = default)`

Récupère une liste **paginée** (page par page).

#### Paramètres
|  Paramètre | Description  |
| ------------ | ------------ |
|    `specification`    |  Spécification avec `PageIndex`, `PageSize`, filtres. |
|   `cancellationToken`      |      Jeton d'annulation optionnel.  |
|   |   |
 

#### Exceptions
| Exception  | Condition  |
| ------------ | ------------ |
|   `ArgumentNullException`  |   Si `specification` est `null`. |
|   `ArgumentOutOfRangeException`       | Si `PageIndex < 1` ou `PageSize < 1`.  |
 

#### Exemple

``` csharp
var spec = new PaginationSpecification<Product>(1, 10);
var paginated = await repository.GetListAsync(spec);
// paginated.Items, paginated.TotalPages, paginated.HasNextPage
```

------------------------------------------------------------------------

### 9. `GetListAsync<TEntity, TProjectedType>(PaginationSpecification<TEntity> specification, Expression<Func<TEntity, TProjectedType>> selectExpression, CancellationToken = default)`

Récupère une liste **paginée et projetée**.

#### Paramètres
| Paramètre |   Description|
| ------------ | ------------ |
|   `specification`         | Spécification de pagination.  |
|    `selectExpression`     |  Projection vers un DTO. |
|  `cancellationToken`    | Jeton d'annulation optionnel.  |
 

#### Exemple

``` csharp
var spec = new PaginationSpecification<Product>(1, 10);
var paginatedDtos = await repository.GetListAsync(
    spec,
    p => new ProductDto { Name = p.Name, Price = p.Price }
);
```

------------------------------------------------------------------------

## 🚀 Méthodes avancées (recommandées)

### 10. `GetDeletedListAsync<TEntity>`

Récupère les entités **soft-deleted** (pour audit ou restauration).

#### Exemple

``` csharp
var deleted = await repository.GetDeletedListAsync<Product>();
```

------------------------------------------------------------------------

### 11. `GetDistinctByAsync<TEntity, TKey>`

Récupère les valeurs **uniques** d'une propriété (ex : catégories).

#### Exemple

``` csharp
var categories = await repository.GetDistinctByAsync<Product, string>(p => p.Category);
```

------------------------------------------------------------------------

### 12. `TryGetListAsync<TEntity>`

Tente de récupérer une liste sans lever d'exception.

#### Exemple

``` csharp
var (success, items) = await repository.TryGetListAsync<Product>(p => p.IsActive);
if (success) { /* traitement */ }
```

------------------------------------------------------------------------

## 📌 Bonnes pratiques

✅ Utiliser **AsNoTracking()** pour les listes en lecture seule →
meilleures performances\
✅ Utiliser la **projection (`Select`)** pour réduire le trafic → moins
de données chargées en mémoire\
✅ Toujours **paginer les grandes listes** → évite les
`OutOfMemoryException` et optimise les requêtes SQL\
✅ Appliquer des **Specifications** pour réutiliser les filtres → code
plus propre et maintenable\
✅ Combiner **pagination + projection** pour les API → meilleure
scalabilité\
✅ Utiliser `TryGetListAsync` dans les scénarios batch/import →
robustesse accrue\
✅ Monitorer les **requêtes SQL générées** (ex. via EF Core logging) →
éviter les `N+1 queries`\
✅ Documenter et centraliser la logique de récupération dans le
repository → cohérence et lisibilité
