# Méthodes de Récupération dans le Repository

## Méthode `GetListAsync<TEntity>`

- **Description :** Récupère de manière asynchrone une liste d'entités du type spécifié depuis la base de données.

- **Paramètres :**
  - `CancellationToken cancellationToken` : Un jeton d'annulation pour annuler l'opération.

- **Retourne :** Une tâche qui représente l'opération asynchrone. Le résultat de la tâche contient la liste des entités.

- **Exemple d'Utilisation :**

  ```
  var products = await repository.GetListAsync<Product>();
  ```
## Méthode GetListAsync<TEntity>(bool asNoTracking)
Description : Récupère de manière asynchrone une liste d'entités du type spécifié depuis la base de données, sans suivi optionnellement.

Paramètres :

bool asNoTracking : Vrai pour récupérer les entités sans suivi ; sinon, faux.
CancellationToken cancellationToken : Un jeton d'annulation pour annuler l'opération.
Retourne : Une tâche qui représente l'opération asynchrone. Le résultat de la tâche contient la liste des entités.

Exemple d'Utilisation :

  ```
var products = await repository.GetListAsync<Product>(true);
  ```

## Méthode GetListAsync<TEntity>(Func<IQueryable<TEntity>, IIncludableQueryable<TEntity, object>> includes)
Description : Récupère de manière asynchrone une liste d'entités du type spécifié depuis la base de données, incluant optionnellement des entités liées.

Paramètres :

Func<IQueryable<TEntity>, IIncludableQueryable<TEntity, object>> includes : Une fonction pour spécifier les entités liées à inclure dans la requête.
CancellationToken cancellationToken : Un jeton d'annulation pour annuler l'opération.
Retourne : Une tâche qui représente l'opération asynchrone. Le résultat de la tâche contient la liste des entités.

Exemple d'Utilisation :

  ```
var products = await repository.GetListAsync<Product>(query => query.Include(p => p.Category));
  ```
## Méthode GetListAsync<TEntity>(Expression<Func<TEntity, bool>> condition)
Description : Récupère de manière asynchrone une liste filtrée d'entités du type spécifié depuis la base de données.

Paramètres :

Expression<Func<TEntity, bool>> condition : La condition pour filtrer les entités.
CancellationToken cancellationToken : Un jeton d'annulation pour annuler l'opération.
Retourne : Une tâche qui représente l'opération asynchrone. Le résultat de la tâche contient la liste filtrée des entités.

Exemple d'Utilisation :


  ```
var products = await repository.GetListAsync<Product>(p => p.Price > 100);
  ```
## Méthode GetListAsync<TEntity>(Specification<TEntity> specification)
Description : Récupère de manière asynchrone une liste d'entités du type spécifié depuis la base de données en utilisant la spécification fournie.

Paramètres :

Specification<TEntity> specification : La spécification à appliquer à la requête.
CancellationToken cancellationToken : Un jeton d'annulation pour annuler l'opération.
Retourne : Une tâche qui représente l'opération asynchrone. Le résultat de la tâche contient la liste des entités.

Exemple d'Utilisation :

  ```
var spec = new Specification<Product>(p => p.Price > 100);
var products = await repository.GetListAsync(spec);
  ```

## Méthode GetListAsync<TEntity, TProjectedType>(Expression<Func<TEntity, TProjectedType>> selectExpression)
Description : Récupère de manière asynchrone une liste projetée d'entités du type spécifié depuis la base de données.

Paramètres :

Expression<Func<TEntity, TProjectedType>> selectExpression : L'expression pour sélectionner et projeter les entités.
CancellationToken cancellationToken : Un jeton d'annulation pour annuler l'opération.
Retourne : Une tâche qui représente l'opération asynchrone. Le résultat de la tâche contient la liste projetée des entités.

Exceptions :

ArgumentNullException : Lancée lorsque l'expression de sélection fournie est null.
Exemple d'Utilisation :

  ```
var projectedProducts = await repository.GetListAsync<Product, ProjectedProduct>(p => new ProjectedProduct { Name = p.Name, Price = p.Price });
  ```
## Méthode GetListAsync<TEntity, TProjectedType>(Expression<Func<TEntity, bool>> condition, Expression<Func<TEntity, TProjectedType>> selectExpression)
Description : Récupère de manière asynchrone une liste filtrée et projetée d'entités du type spécifié depuis la base de données.

Paramètres :

Expression<Func<TEntity, bool>> condition : La condition pour filtrer les entités.
Expression<Func<TEntity, TProjectedType>> selectExpression : L'expression pour sélectionner et projeter les entités.
CancellationToken cancellationToken : Un jeton d'annulation pour annuler l'opération.
Retourne : Une tâche qui représente l'opération asynchrone. Le résultat de la tâche contient la liste filtrée et projetée des entités.

Exceptions :

ArgumentNullException : Lancée lorsque l'expression de sélection fournie est null.
Exemple d'Utilisation :

  ```
var filteredProjectedProducts = await repository.GetListAsync<Product, ProjectedProduct>(p => p.Price > 100, p => new ProjectedProduct { Name = p.Name, Price = p.Price });
  ```

## Méthode GetListAsync<TEntity>(PaginationSpecification<TEntity> specification)
Description : Récupère de manière asynchrone une liste paginée d'entités du type spécifié depuis la base de données en utilisant la spécification de pagination fournie.

Paramètres :

PaginationSpecification<TEntity> specification : La spécification de pagination à appliquer à la requête.
CancellationToken cancellationToken : Un jeton d'annulation pour annuler l'opération.
Retourne : Une tâche qui représente l'opération asynchrone. Le résultat de la tâche contient la liste paginée des entités.

Exceptions :

ArgumentNullException : Lancée lorsque la spécification de pagination fournie est null.
Exemple d'Utilisation :
  ```
var paginatedSpec = new PaginationSpecification<Product>(p => p.Price > 100, 1, 10);
var paginatedProducts = await repository.GetListAsync(paginatedSpec);
  ```

## Méthode GetListAsync<TEntity, TProjectedType>(PaginationSpecification<TEntity> specification, Expression<Func<TEntity, TProjectedType>> selectExpression)
Description : Récupère de manière asynchrone une liste paginée et projetée d'entités du type spécifié depuis la base de données en utilisant la spécification de pagination fournie.

Paramètres :

PaginationSpecification<TEntity> specification : La spécification de pagination à appliquer à la requête.
Expression<Func<TEntity, TProjectedType>> selectExpression : L'expression pour sélectionner et projeter les entités.
CancellationToken cancellationToken : Un jeton d'annulation pour annuler l'opération.
Retourne : Une tâche qui représente l'opération asynchrone. Le résultat de la tâche contient la liste paginée et projetée des entités.

Exceptions :

ArgumentNullException : Lancée lorsque la spécification de pagination ou l'expression de sélection fournies sont null.
Exemple d'Utilisation :

  ```
var paginatedSpec = new PaginationSpecification<Product>(p => p.Price > 100, 1, 10);
var paginatedProjectedProducts = await repository.GetListAsync<Product, ProjectedProduct>(paginatedSpec, p => new ProjectedProduct { Name = p.Name, Price = p.Price });
  ```
