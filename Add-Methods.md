# Classe `Repository<TDbContext>`

Cette classe implémente des méthodes pour ajouter des entités à un contexte de base de données utilisant Entity Framework Core.

## Sommaire des Méthodes

1. [Ajouter une Entité](#ajouter-une-entité)
2. [Ajouter une Entité de Manière Asynchrone](#ajouter-une-entité-de-manière-asynchrone)
3. [Ajouter une Collection d'Entités](#ajouter-une-collection-dentités)
4. [Ajouter une Collection d'Entités de Manière Asynchrone](#ajouter-une-collection-dentités-de-manière-asynchrone)
5. [Insérer une Entité de Manière Asynchrone](#insérer-une-entité-de-manière-asynchrone)
6. [Insérer une Collection d'Entités de Manière Asynchrone](#insérer-une-collection-dentités-de-manière-asynchrone)

---

## Ajouter une Entité

- **Description** : Ajoute synchronement une entité unique au contexte de base de données.
- **Paramètres** : `TEntity entity` (l'entité à ajouter).
- **Exceptions** : Lance `ArgumentNullException` si `entity` est null.
### Exemple d'Utilisation de la Méthode `Add`

Supposons que vous ayez une entité `Product` dérivée de `BaseEntity`. Voici comment vous pourriez utiliser la méthode `Add` pour ajouter un nouveau produit à votre contexte de base de données :

```csharp
// Création d'une nouvelle instance de Product
var newProduct = new Product
{
    Name = "Nouveau Produit",
    Price = 99.99,
    Category = "Électronique"
};

// Appel de la méthode Add sur votre repository
repository.Add(newProduct);

// Sauvegarde des modifications dans la base de données
repository.SaveChanges();
```
---

## Ajouter une Entité de Manière Asynchrone

- **Description** : Ajoute de manière asynchrone une entité unique au contexte de base de données.
- **Paramètres** : 
  - `TEntity entity` (l'entité à ajouter).
  - `CancellationToken cancellationToken` (jeton d'annulation optionnel).
- **Retourne** : Une tâche représentant l'opération asynchrone.
- **Exceptions** : Lance `ArgumentNullException` si `entity` est null.

### Exemple d'Utilisation de la Méthode `AddAsync`

Supposons que vous ayez une entité `Product` dérivée de `BaseEntity`. Voici comment vous pourriez utiliser la méthode `AddAsync` pour ajouter de manière asynchrone un nouveau produit à votre contexte de base de données :

```csharp
// Création d'une nouvelle instance de Product
var newProduct = new Product
{
    Name = "Nouveau Produit Asynchrone",
    Price = 149.99,
    Category = "Mode"
};

// Appel de la méthode AddAsync sur votre repository
await repository.AddAsync(newProduct);

// Sauvegarde des modifications dans la base de données de manière asynchrone
await repository.SaveChangesAsync();
```

---

## Ajouter une Collection d'Entités

- **Description** : Ajoute synchronement une collection d'entités au contexte de base de données.
- **Paramètres** : `IEnumerable<TEntity> entities` (la collection d'entités à ajouter).
- **Exceptions** : Lance `ArgumentNullException` si `entities` est null.
### Exemple d'Utilisation de la Méthode `Add` avec une Collection d'Entités

Supposons que vous ayez une liste de produits (`List<Product>`) dérivée de `BaseEntity`. Voici comment vous pourriez utiliser la méthode `Add` pour ajouter plusieurs produits à votre contexte de base de données en une seule opération :

```csharp
// Création d'une liste de nouveaux produits
var newProducts = new List<Product>
{
    new Product { Name = "Produit 1", Price = 49.99, Category = "Électronique" },
    new Product { Name = "Produit 2", Price = 79.99, Category = "Maison" },
    new Product { Name = "Produit 3", Price = 29.99, Category = "Jardin" }
};

// Appel de la méthode Add sur votre repository
repository.Add(newProducts);

// Sauvegarde des modifications dans la base de données
repository.SaveChanges();

```
---

## Ajouter une Collection d'Entités de Manière Asynchrone

- **Description** : Ajoute de manière asynchrone une collection d'entités au contexte de base de données.
- **Paramètres** : 
  - `IEnumerable<TEntity> entities` (la collection d'entités à ajouter).
  - `CancellationToken cancellationToken` (jeton d'annulation optionnel).
- **Retourne** : Une tâche représentant l'opération asynchrone.
- **Exceptions** : Lance `ArgumentNullException` si `entities` est null.
### Exemple d'Utilisation de la Méthode `AddAsync` avec une Collection d'Entités

Supposons que vous ayez une liste de produits (`List<Product>`) dérivée de `BaseEntity`. Voici comment vous pourriez utiliser la méthode `AddAsync` pour ajouter de manière asynchrone plusieurs produits à votre contexte de base de données :

```csharp
// Création d'une liste de nouveaux produits
var newProducts = new List<Product>
{
    new Product { Name = "Produit A", Price = 99.99, Category = "Électronique" },
    new Product { Name = "Produit B", Price = 149.99, Category = "Maison" },
    new Product { Name = "Produit C", Price = 79.99, Category = "Jardin" }
};

// Appel de la méthode AddAsync sur votre repository
await repository.AddAsync(newProducts);

// Sauvegarde des modifications dans la base de données de manière asynchrone
await repository.SaveChangesAsync();
```
---

## Insérer une Entité de Manière Asynchrone

- **Description** : Insère de manière asynchrone une entité unique dans le contexte de base de données et retourne ses valeurs de clé primaire.
- **Paramètres** : 
  - `TEntity entity` (l'entité à insérer).
  - `CancellationToken cancellationToken` (jeton d'annulation optionnel).
- **Retourne** : Un tableau de valeurs de clé primaire de l'entité insérée.
- **Exceptions** : Lance `ArgumentNullException` si `entity` est null.
### Exemple d'Utilisation de la Méthode `InsertAsync`

Supposons que vous ayez une entité `Product` dérivée de `BaseEntity`. Voici comment vous pourriez utiliser la méthode `InsertAsync` pour insérer de manière asynchrone un nouveau produit dans votre contexte de base de données et obtenir ses valeurs de clé primaire :

```csharp
// Création d'une nouvelle instance de Product
var newProduct = new Product
{
    Name = "Nouveau Produit Inséré",
    Price = 199.99,
    Category = "Mode"
};

// Appel de la méthode InsertAsync sur votre repository
var primaryKeyValues = await repository.InsertAsync(newProduct);

// Affichage des valeurs de clé primaire insérées
Console.WriteLine("Valeurs de clé primaire insérées : ");
foreach (var value in primaryKeyValues)
{
    Console.WriteLine(value);
}

// Sauvegarde des modifications dans la base de données de manière asynchrone
await repository.SaveChangesAsync();
```
---

## Insérer une Collection d'Entités de Manière Asynchrone

- **Description** : Insère de manière asynchrone une collection d'entités dans le contexte de base de données.
- **Paramètres** : 
  - `IEnumerable<TEntity> entities` (la collection d'entités à insérer).
  - `CancellationToken cancellationToken` (jeton d'annulation optionnel).
- **Retourne** : Une tâche représentant l'opération asynchrone.
- **Exceptions** : Lance `ArgumentNullException` si `entities` est null.
### Exemple d'Utilisation de la Méthode `InsertAsync` avec une Collection d'Entités

Supposons que vous ayez une liste de produits (`List<Product>`) dérivée de `BaseEntity`. Voici comment vous pourriez utiliser la méthode `InsertAsync` pour insérer de manière asynchrone plusieurs produits dans votre contexte de base de données :

```csharp
// Création d'une liste de nouveaux produits
var newProducts = new List<Product>
{
    new Product { Name = "Produit X", Price = 299.99, Category = "Électronique" },
    new Product { Name = "Produit Y", Price = 199.99, Category = "Maison" },
    new Product { Name = "Produit Z", Price = 149.99, Category = "Jardin" }
};

// Appel de la méthode InsertAsync sur votre repository
await repository.InsertAsync(newProducts);

// Sauvegarde des modifications dans la base de données de manière asynchrone
await repository.SaveChangesAsync();
```