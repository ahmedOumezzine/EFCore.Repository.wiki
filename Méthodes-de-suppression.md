# Méthodes de Suppression dans le Repository

## Méthode `Remove<TEntity>`

- **Description :** Supprime de manière synchrone une entité du contexte de la base de données.

- **Paramètres :**
  - `TEntity entity` : L'entité à supprimer du contexte.

- **Exceptions :**
  - `ArgumentNullException` : Lancée lorsque l'entité fournie est null.

- **Exemple d'Utilisation :**

  ```
  var product = repository.FindById<Product>(productId);
  repository.Remove(product);
  repository.SaveChanges();
  ```
## Méthode Remove<TEntity>
- **Description :** Supprime de manière synchrone une collection d'entités spécifiée du contexte de base de données.
- **Paramètres :**
IEnumerable<TEntity> entities : La collection d'entités à supprimer du contexte.
- m2**Exceptions :**
ArgumentNullException : Lancée lorsque la collection d'entités fournie est null.
- **Exemple d'Utilisation :**
```
var products = repository.GetAll<Product>().ToList();
repository.Remove(products);
repository.SaveChanges();
```
## Méthode DeleteAsync<TEntity>
- **Description :** Supprime de manière asynchrone une entité spécifiée du contexte de base de données et enregistre les modifications.
- **Paramètres :**
TEntity entity : L'entité à supprimer du contexte.
CancellationToken cancellationToken : Jeton d'annulation optionnel pour l'opération asynchrone.
Retourne : Une tâche représentant l'opération asynchrone avec le nombre d'entrées d'état écrites dans la base de données.
- **Exceptions :**
ArgumentNullException : Lancée lorsque l'entité fournie est null.
- **Exemple d'Utilisation :**

```
var product = await repository.FindAsync<Product>(productId);
await repository.DeleteAsync(product);
await repository.SaveChangesAsync();
```
## Méthode DeleteAsync<TEntity>

- **Description :** Supprime de manière asynchrone une collection d'entités spécifiée du contexte de base de données et enregistre les modifications.
- **Pmaramètres :**
IEnumerable<TEntity> entities : La collection d'entités à supprimer du contexte.
CancellationToken cancellationToken : Jeton d'annulation optionnel pour l'opération asynchrone.
Retourne : Une tâche représentant l'opération asynchrone avec le nombre d'entrées d'état écrites dans la base de données.
- **Exceptions :**
ArgumentNullException : Lancée lorsque la collection d'entités fournie est null.
- **Exemple d'Utilisation :**

```
var products = await repository.GetAllAsync<Product>();
await repository.DeleteAsync(products);
await repository.SaveChangesAsync();
```