# Méthodes de Mise à Jour dans le Repository

## Méthode `Update<TEntity>`
### Description
Met à jour de manière synchrone une entité spécifiée dans la base de données.

- **Paramètres :**
  - `TEntity entity` : L'entité à mettre à jour.

- **Exceptions :**
  - `ArgumentNullException` : Lancée lorsque l'entité est null.
  - `InvalidOperationException` : Lancée si le type d'entité n'est pas partie du modèle DbContext d'EF Core ou si la valeur de la clé primaire de l'entité n'est pas valide.

### Exemple d'Utilisation  
 ```csharp
  var product = repository.FindById<Product>(productId);
  product.Name = "Updated Product";
  repository.Update(product);
  repository.SaveChanges();
```

## Méthode Update<TEntity>
### Description : 
Met à jour de manière synchrone une collection d'entités spécifiée dans la base de données.

- **Paramètres :**
  - IEnumerable<TEntity> entities : La collection d'entités à mettre à jour.
- **Exceptions :**

  - ArgumentNullException : Lancée lorsque la collection d'entités est null.
### Exemple d'Utilisation :
```
var products = repository.GetAll<Product>().ToList();
products.ForEach(p => p.Price += 10.0);
repository.Update(products);
repository.SaveChanges();
```

## Méthode UpdateAsync<TEntity>
### Description : 
Met à jour de manière asynchrone une entité spécifiée dans la base de données.

- **Paramètres :**

  - TEntity entity : L'entité à mettre à jour.
  - CancellationToken cancellationToken : Jeton d'annulation optionnel pour l'opération asynchrone.
Retourne : Une tâche représentant l'opération asynchrone avec le nombre d'entités mises à jour.

- **Exceptions :**

  - ArgumentNullException : Lancée lorsque l'entité est null.
  - InvalidOperationException : Lancée si le type d'entité n'est pas partie du modèle DbContext d'EF Core ou si la valeur de la clé primaire de l'entité n'est pas valide.
### Exemple d'Utilisation :
  ```
var product = await repository.FindAsync<Product>(productId);
product.Price += 20.0;
await repository.UpdateAsync(product); 
  ```
## Méthode UpdateAsync<TEntity>
### Description :
 Met à jour de manière asynchrone une collection d'entités spécifiée dans la base de données.

- **Paramètres :**

  - IEnumerable<TEntity> entities : La collection d'entités à mettre à jour.
  - CancellationToken cancellationToken : Jeton d'annulation optionnel pour l'opération asynchrone.
- **Retourne** : Une tâche représentant l'opération asynchrone avec le nombre d'entités mises à jour.

- **Exceptions :**

  - ArgumentNullException : Lancée lorsque la collection d'entités est null.
### Exemple d'Utilisation :
  ```
var products = await repository.GetAllAsync<Product>();
products.ForEach(p => p.Price += 5.0);
await repository.UpdateAsync(products); 
  ```