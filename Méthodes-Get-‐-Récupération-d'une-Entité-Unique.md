# Méthodes Get - Récupération d'une Entité Unique

Cette page documente les méthodes de récupération d'une entité unique de la classe `Repository<TDbContext>` dans la bibliothèque `AhmedOumezzine.EFCore.Repository`. Ces méthodes sont conçues pour récupérer une seule entité depuis la base de données, avec prise en charge des filtres, projections, inclusions, spécifications et opérations sécurisées. Toutes les méthodes excluent automatiquement les entités marquées comme supprimées (soft-delete, où `IsDeleted = true`), sauf indication contraire.

Les méthodes font partie de l'interface `IRepository` et opèrent sur des entités héritant de `BaseEntity`. Elles utilisent Entity Framework Core pour les opérations sur la base de données et supportent l'exécution asynchrone avec des tokens d'annulation.

## Table des matières
- [GetAsync](#getasync)
  - [GetAsync (Par Condition)](#getasync-par-condition)
  - [GetAsync (Par Spécification)](#getasync-par-spécification)
  - [GetAsync (Projection)](#getasync-projection)
- [GetAsyncOrDefault](#getasyncordefault)
- [FindAsync](#findasync)
- [TryGetAsync](#trygetasync)
- [GetFirstOrThrowAsync](#getfirstorthrowasync)
- [ExistsAndFetchAsync](#existsandfetchasync)
- [GetOnlyAsync](#getonlyasync)

## GetAsync

La méthode `GetAsync` récupère la première entité correspondant aux critères spécifiés, ou `null` si aucune entité n'est trouvée. Elle propose plusieurs surcharges pour une flexibilité accrue, incluant le filtrage par condition, l'inclusion de données liées, la désactivation du suivi, et l'utilisation de spécifications ou projections.

### GetAsync (Par Condition)

Récupère la première entité correspondant à une condition, avec suivi et inclusions optionnels.

#### Surcharges
```csharp
Task<TEntity> GetAsync<TEntity>(
    Expression<Func<TEntity, bool>> condition,
    CancellationToken cancellationToken = default)
    where TEntity : BaseEntity

Task<TEntity> GetAsync<TEntity>(
    Expression<Func<TEntity, bool>> condition,
    bool asNoTracking,
    CancellationToken cancellationToken = default)
    where TEntity : BaseEntity

Task<TEntity> GetAsync<TEntity>(
    Expression<Func<TEntity, bool>> condition,
    Func<IQueryable<TEntity>, IIncludableQueryable<TEntity, object>> includes,
    CancellationToken cancellationToken = default)
    where TEntity : BaseEntity

Task<TEntity> GetAsync<TEntity>(
    Expression<Func<TEntity, bool>> condition,
    Func<IQueryable<TEntity>, IIncludableQueryable<TEntity, object>> includes,
    bool asNoTracking,
    CancellationToken cancellationToken = default)
    where TEntity : BaseEntity
```

#### Paramètres
| Paramètre          | Type                                                  | Description                                                                 |
|--------------------|-------------------------------------------------------|-----------------------------------------------------------------------------|
| `condition`        | `Expression<Func<TEntity, bool>>`                     | La condition pour filtrer l'entité. Si `null`, retourne la première entité non supprimée. |
| `asNoTracking`     | `bool`                                                | Si `true`, l'entité n'est pas suivie par le contexte (par défaut : `false`). |
| `includes`         | `Func<IQueryable<TEntity>, IIncludableQueryable<TEntity, object>>` | Fonction optionnelle pour inclure des données liées (ex. propriétés de navigation). |
| `cancellationToken`| `CancellationToken`                                    | Token optionnel pour annuler l'opération.                                    |

#### Retour
- `Task<TEntity>` : La première entité correspondant à la condition, ou `null` si aucune n'est trouvée. Les entités soft-deleted sont exclues.

#### Exceptions
- `OperationCanceledException` : Levée si l'opération est annulée via `cancellationToken`.

#### Exemple
```csharp
// Récupérer un produit par son nom
var produit = await repository.GetAsync<Product>(p => p.Name == "Ordinateur");

// Récupérer un produit avec sa catégorie, sans suivi
var produitAvecCategorie = await repository.GetAsync<Product>(
    p => p.Name == "Ordinateur",
    q => q.Include(p => p.Category),
    asNoTracking: true);
```

### GetAsync (Par Spécification)

Récupère la première entité correspondant à une spécification, avec suivi optionnel.

#### Surcharges
```csharp
Task<TEntity> GetAsync<TEntity>(
    Specification<TEntity> specification,
    CancellationToken cancellationToken = default)
    where TEntity : BaseEntity

Task<TEntity> GetAsync<TEntity>(
    Specification<TEntity> specification,
    bool asNoTracking,
    CancellationToken cancellationToken = default)
    where TEntity : BaseEntity
```

#### Paramètres
| Paramètre          | Type                     | Description                                                                 |
|--------------------|--------------------------|-----------------------------------------------------------------------------|
| `specification`    | `Specification<TEntity>` | La spécification définissant les critères et inclusions de la requête.       |
| `asNoTracking`     | `bool`                   | Si `true`, l'entité n'est pas suivie par le contexte (par défaut : `false`). |
| `cancellationToken`| `CancellationToken`       | Token optionnel pour annuler l'opération.                                    |

#### Retour
- `Task<TEntity>` : La première entité correspondant à la spécification, ou `null` si aucune n'est trouvée. Les entités soft-deleted sont exclues.

#### Exceptions
- `ArgumentNullException` : Levée si `specification` est `null`.
- `OperationCanceledException` : Levée si l'opération est annulée via `cancellationToken`.

#### Exemple
```csharp
// Définir une spécification
var specProduitActif = new Specification<Product>(q => q.Where(p => p.IsActive));

// Récupérer un produit avec la spécification
var produit = await repository.GetAsync(specProduitActif);
```

### GetAsync (Projection)

Récupère une entité projetée (ex. DTO) basée sur une condition ou une spécification.

#### Surcharges
```csharp
Task<TProjectedType> GetAsync<TEntity, TProjectedType>(
    Expression<Func<TEntity, bool>> condition,
    Expression<Func<TEntity, TProjectedType>> selectExpression,
    CancellationToken cancellationToken = default)
    where TEntity : BaseEntity
    where TProjectedType : class

Task<TProjectedType> GetAsync<TEntity, TProjectedType>(
    Specification<TEntity> specification,
    Expression<Func<TEntity, TProjectedType>> selectExpression,
    CancellationToken cancellationToken = default)
    where TEntity : BaseEntity
    where TProjectedType : class
```

#### Paramètres
| Paramètre          | Type                                                  | Description                                                                 |
|--------------------|-------------------------------------------------------|-----------------------------------------------------------------------------|
| `condition`        | `Expression<Func<TEntity, bool>>`                     | La condition pour filtrer l'entité. Si `null`, retourne la première entité non supprimée (pour la surcharge par condition). |
| `specification`    | `Specification<TEntity>`                              | La spécification définissant les critères et inclusions de la requête.       |
| `selectExpression` | `Expression<Func<TEntity, TProjectedType>>`           | L'expression de projection pour transformer l'entité en DTO.                |
| `cancellationToken`| `CancellationToken`                                    | Token optionnel pour annuler l'opération.                                    |

#### Retour
- `Task<TProjectedType>` : L'entité projetée, ou `null` si aucune n'est trouvée. Les entités soft-deleted sont exclues.

#### Exceptions
- `ArgumentNullException` : Levée si `selectExpression` est `null`, ou si `specification` est `null` (pour la surcharge par spécification).
- `OperationCanceledException` : Levée si l'opération est annulée via `cancellationToken`.

#### Exemple
```csharp
// Projeter un produit vers un DTO
var produitDto = await repository.GetAsync<Product, ProductDto>(
    p => p.Name == "Ordinateur",
    p => new ProductDto { Name = p.Name, Price = p.Price });

// Projeter avec une spécification
var spec = new Specification<Product>(q => q.Where(p => p.Name == "Ordinateur"));
var produitDto = await repository.GetAsync<Product, ProductDto>(
    spec,
    p => new ProductDto { Name = p.Name, Price = p.Price });
```

## GetAsyncOrDefault

Alias de `GetAsync` (par condition) pour plus de clarté sémantique. Récupère la première entité correspondant à la condition, ou `null` si aucune n'est trouvée.

#### Signature
```csharp
Task<TEntity> GetAsyncOrDefault<TEntity>(
    Expression<Func<TEntity, bool>> condition,
    CancellationToken cancellationToken = default)
    where TEntity : BaseEntity
```

#### Paramètres
| Paramètre          | Type                                     | Description                                                                 |
|--------------------|------------------------------------------|-----------------------------------------------------------------------------|
| `condition`        | `Expression<Func<TEntity, bool>>`        | La condition pour filtrer l'entité. Si `null`, retourne la première entité non supprimée. |
| `cancellationToken`| `CancellationToken`                       | Token optionnel pour annuler l'opération.                                    |

#### Retour
- `Task<TEntity>` : La première entité correspondant à la condition, ou `null` si aucune n'est trouvée. Les entités soft-deleted sont exclues.

#### Exceptions
- `OperationCanceledException` : Levée si l'opération est annulée via `cancellationToken`.

#### Exemple
```csharp
// Récupérer un produit ou la valeur par défaut (null)
var produit = await repository.GetAsyncOrDefault<Product>(p => p.Name == "Ordinateur");
```

## FindAsync

Alias de `GetAsync` (par condition) pour plus de clarté sémantique. Récupère la première entité correspondant à la condition, ou `null` si aucune n'est trouvée.

#### Signature
```csharp
Task<TEntity> FindAsync<TEntity>(
    Expression<Func<TEntity, bool>> condition,
    CancellationToken cancellationToken = default)
    where TEntity : BaseEntity
```

#### Paramètres
| Paramètre          | Type                                     | Description                                                                 |
|--------------------|------------------------------------------|-----------------------------------------------------------------------------|
| `condition`        | `Expression<Func<TEntity, bool>>`        | La condition pour filtrer l'entité. Si `null`, retourne la première entité non supprimée. |
| `cancellationToken`| `CancellationToken`                       | Token optionnel pour annuler l'opération.                                    |

#### Retour
- `Task<TEntity>` : La première entité correspondant à la condition, ou `null` si aucune n'est trouvée. Les entités soft-deleted sont exclues.

#### Exceptions
- `OperationCanceledException` : Levée si l'opération est annulée via `cancellationToken`.

#### Exemple
```csharp
// Trouver un produit par son nom
var produit = await repository.FindAsync<Product>(p => p.Name == "Ordinateur");
```

## TryGetAsync

Tente de récupérer une entité sans lever d'exceptions, en retournant un tuple indiquant le succès et l'entité.

#### Signature
```csharp
Task<(bool Success, TEntity Entity)> TryGetAsync<TEntity>(
    Expression<Func<TEntity, bool>> condition,
    CancellationToken cancellationToken = default)
    where TEntity : BaseEntity
```

#### Paramètres
| Paramètre          | Type                                     | Description                                                                 |
|--------------------|------------------------------------------|-----------------------------------------------------------------------------|
| `condition`        | `Expression<Func<TEntity, bool>>`        | La condition pour filtrer l'entité. Si `null`, retourne la première entité non supprimée. |
| `cancellationToken`| `CancellationToken`                       | Token optionnel pour annuler l'opération.                                    |

#### Retour
- `Task<(bool Success, TEntity Entity)>` : Un tuple où `Success` est `true` et `Entity` est l'entité correspondante si trouvée ; sinon, `Success` est `false` et `Entity` est `null`. Les entités soft-deleted sont exclues.

#### Exceptions
- `OperationCanceledException` : Levée si l'opération est annulée via `cancellationToken`.

#### Exemple
```csharp
// Récupérer un produit en toute sécurité
var (succes, produit) = await repository.TryGetAsync<Product>(p => p.Name == "Ordinateur");
if (succes)
{
    Console.WriteLine($"Produit trouvé : {produit.Name}");
}
else
{
    Console.WriteLine("Produit non trouvé.");
}
```

## GetFirstOrThrowAsync

Récupère la première entité correspondant à la condition ou lève une exception si aucune n'est trouvée.

#### Signature
```csharp
Task<TEntity> GetFirstOrThrowAsync<TEntity>(
    Expression<Func<TEntity, bool>> condition,
    string errorMessage = null,
    CancellationToken cancellationToken = default)
    where TEntity : BaseEntity
```

#### Paramètres
| Paramètre          | Type                                     | Description                                                                 |
|--------------------|------------------------------------------|-----------------------------------------------------------------------------|
| `condition`        | `Expression<Func<TEntity, bool>>`        | La condition pour filtrer l'entité. Si `null`, retourne la première entité non supprimée. |
| `errorMessage`     | `string`                                 | Message d'erreur personnalisé optionnel pour l'exception si aucune entité n'est trouvée. |
| `cancellationToken`| `CancellationToken`                       | Token optionnel pour annuler l'opération.                                    |

#### Retour
- `Task<TEntity>` : La première entité correspondant à la condition.

#### Exceptions
- `InvalidOperationException` : Levée si aucune entité n'est trouvée, avec le message `errorMessage` ou un message par défaut.
- `OperationCanceledException` : Levée si l'opération est annulée via `cancellationToken`.

#### Exemple
```csharp
// Récupérer un produit ou lever une exception
try
{
    var produit = await repository.GetFirstOrThrowAsync<Product>(
        p => p.Name == "Ordinateur",
        "Produit non trouvé.");
}
catch (InvalidOperationException ex)
{
    Console.WriteLine(ex.Message); // Affiche : Produit non trouvé.
}
```

## ExistsAndFetchAsync

Vérifie si une entité existe et la retourne si trouvée, réduisant les allers-retours à la base de données dans les scénarios de "vérification et chargement".

#### Signature
```csharp
Task<(bool Exists, TEntity Entity)> ExistsAndFetchAsync<TEntity>(
    Expression<Func<TEntity, bool>> condition,
    CancellationToken cancellationToken = default)
    where TEntity : BaseEntity
```

#### Paramètres
| Paramètre          | Type                                     | Description                                                                 |
|--------------------|------------------------------------------|-----------------------------------------------------------------------------|
| `condition`        | `Expression<Func<TEntity, bool>>`        | La condition pour filtrer l'entité. Si `null`, retourne la première entité non supprimée. |
| `cancellationToken`| `CancellationToken`                       | Token optionnel pour annuler l'opération.                                    |

#### Retour
- `Task<(bool Exists, TEntity Entity)>` : Un tuple où `Exists` est `true` et `Entity` est l'entité correspondante si trouvée ; sinon, `Exists` est `false` et `Entity` est `null`. Les entités soft-deleted sont exclues.

#### Exceptions
- `OperationCanceledException` : Levée si l'opération est annulée via `cancellationToken`.

#### Exemple
```csharp
// Vérifier l'existence et récupérer un produit
var (existe, produit) = await repository.ExistsAndFetchAsync<Product>(p => p.Name == "Ordinateur");
if (existe)
{
    Console.WriteLine($"Produit trouvé : {produit.Name}");
}
else
{
    Console.WriteLine("Produit non trouvé.");
}
```

## GetOnlyAsync

Récupère une seule valeur de propriété (ex. Nom, Email) d'une entité.

#### Signature
```csharp
Task<TProperty> GetOnlyAsync<TEntity, TProperty>(
    Expression<Func<TEntity, bool>> condition,
    Expression<Func<TEntity, TProperty>> propertySelector,
    CancellationToken cancellationToken = default)
    where TEntity : BaseEntity
```

#### Paramètres
| Paramètre          | Type                                     | Description                                                                 |
|--------------------|------------------------------------------|-----------------------------------------------------------------------------|
| `condition`        | `Expression<Func<TEntity, bool>>`        | La condition pour filtrer l'entité.                                         |
| `propertySelector` | `Expression<Func<TEntity, TProperty>>`   | L'expression pour sélectionner la propriété (ex. `p => p.Name`).            |
| `cancellationToken`| `CancellationToken`                       | Token optionnel pour annuler l'opération.                                    |

#### Retour
- `Task<TProperty>` : La valeur de la propriété sélectionnée, ou `default` si aucune entité n'est trouvée. Les entités soft-deleted sont exclues.

#### Exceptions
- `ArgumentNullException` : Levée si `condition` ou `propertySelector` est `null`.
- `OperationCanceledException` : Levée si l'opération est annulée via `cancellationToken`.

#### Exemple
```csharp
// Récupérer uniquement le nom d'un produit
var nomProduit = await repository.GetOnlyAsync<Product, string>(
    p => p.Name == "Ordinateur",
    p => p.Name);
Console.WriteLine($"Nom du produit : {nomProduit}");
```

## Remarques
- **Soft-Delete** : Toutes les méthodes (sauf `GetOnlyAsync` lors de la sélection d'une propriété) excluent automatiquement les entités où `IsDeleted = true`.
- **AsNoTracking** : Utilisez `asNoTracking: true` pour les scénarios de lecture seule afin d'améliorer les performances en désactivant le suivi des changements.
- **Spécifications** : La classe `Specification<TEntity>` permet d'encapsuler la logique de requête, incluant les conditions et inclusions. Consultez [Modèle de Spécification](#) pour plus de détails.
- **Annulation** : Toutes les méthodes supportent l'annulation via `CancellationToken` pour gérer les requêtes longues.
- **Données liées** : Utilisez `includes` pour charger les propriétés de navigation (ex. `q => q.Include(p => p.Category)`).

Pour les méthodes de récupération de listes, consultez [GetListMethodsWiki.md](#).