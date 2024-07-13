# Méthodes de Requêtes SQL dans le Repository

## Méthode `ExecuteSqlCommandAsync`

### Overload 1

- **Description :** Exécute de manière asynchrone la requête SQL spécifiée contre la base de données.

- **Paramètres :**
  - `string sql` : La requête SQL à exécuter.
  - `CancellationToken cancellationToken` : Un jeton d'annulation pour annuler l'opération.

- **Retourne :** Une tâche représentant l'opération asynchrone. Le résultat de la tâche représente le nombre de lignes affectées.

- **Exceptions :**
  - `ArgumentNullException` : Lancée lorsque la requête SQL est nulle ou vide.

- **Exemple d'Utilisation :**

  ```
  int rowsAffected = await repository.ExecuteSqlCommandAsync("DELETE FROM Products WHERE Price < 50");
 ```
### Overload 2
Description : Exécute de manière asynchrone la requête SQL spécifiée contre la base de données avec des paramètres.

Paramètres :

string sql : La requête SQL à exécuter.
params object[] parameters : Les paramètres à passer dans la requête SQL.
Retourne : Une tâche représentant l'opération asynchrone. Le résultat de la tâche représente le nombre de lignes affectées.

Exceptions :

ArgumentNullException : Lancée lorsque la requête SQL est nulle ou vide.
Exemple d'Utilisation :
 ```
int rowsAffected = await repository.ExecuteSqlCommandAsync("DELETE FROM Products WHERE Price < @p0", 50);
 ```
### Overload 3
Description : Exécute de manière asynchrone la requête SQL spécifiée contre la base de données avec des paramètres et un jeton d'annulation.

Paramètres :

string sql : La requête SQL à exécuter.
IEnumerable<object> parameters : Les paramètres à passer dans la requête SQL.
CancellationToken cancellationToken : Un jeton d'annulation pour annuler l'opération.
Retourne : Une tâche représentant l'opération asynchrone. Le résultat de la tâche représente le nombre de lignes affectées.

Exceptions :

ArgumentNullException : Lancée lorsque la requête SQL est nulle ou vide.
Exemple d'Utilisation :


 ```
int rowsAffected = await repository.ExecuteSqlCommandAsync("DELETE FROM Products WHERE Price < @p0", new object[] { 50 }, cancellationToken);
 ```
## Méthode GetFromRawSqlAsync<T>
### Overload 1
Description : Exécute de manière asynchrone une requête SQL brute et récupère une liste d'entités de type T depuis la base de données.

Paramètres :

string sql : La requête SQL brute à exécuter.
CancellationToken cancellationToken : Un jeton d'annulation pour annuler l'opération.
Retourne : Une tâche représentant l'opération asynchrone. Le résultat de la tâche contient la liste des entités récupérées depuis la base de données.

Exceptions :

ArgumentNullException : Lancée lorsque la requête SQL est nulle ou vide.
Exemple d'Utilisation :
```
List<Product> products = await repository.GetFromRawSqlAsync<Product>("SELECT * FROM Products");
```

### Overload 2
Description : Exécute de manière asynchrone une requête SQL brute et récupère une liste d'entités de type T depuis la base de données avec un paramètre.

Paramètres :

string sql : La requête SQL brute à exécuter.
object parameter : Le paramètre à passer dans la requête SQL.
CancellationToken cancellationToken : Un jeton d'annulation pour annuler l'opération.
Retourne : Une tâche représentant l'opération asynchrone. Le résultat de la tâche contient la liste des entités récupérées depuis la base de données.

Exceptions :

ArgumentNullException : Lancée lorsque la requête SQL est nulle ou vide.
Exemple d'Utilisation :
 ```
List<Product> products = await repository.GetFromRawSqlAsync<Product>("SELECT * FROM Products WHERE CategoryId = @p0", 1);
 ```
### Overload 3
Description : Exécute de manière asynchrone une requête SQL brute et récupère une liste d'entités de type T depuis la base de données avec des paramètres.

Paramètres :

string sql : La requête SQL brute à exécuter.
IEnumerable<DbParameter> parameters : Les paramètres à passer dans la requête SQL.
CancellationToken cancellationToken : Un jeton d'annulation pour annuler l'opération.
Retourne : Une tâche représentant l'opération asynchrone. Le résultat de la tâche contient la liste des entités récupérées depuis la base de données.

Exceptions :

ArgumentNullException : Lancée lorsque la requête SQL est nulle ou vide.
Exemple d'Utilisation :

 ```
DbParameter parameter = new SqlParameter("@p0", 1);
List<Product> products = await repository.GetFromRawSqlAsync<Product>("SELECT * FROM Products WHERE CategoryId = @p0", new[] { parameter });
 ```
### Overload 4
Description : Exécute de manière asynchrone une requête SQL brute et récupère une liste d'entités de type T depuis la base de données avec des paramètres et un jeton d'annulation.

Paramètres :

string sql : La requête SQL brute à exécuter.
IEnumerable<object> parameters : Les paramètres à passer dans la requête SQL.
CancellationToken cancellationToken : Un jeton d'annulation pour annuler l'opération.
Retourne : Une tâche représentant l'opération asynchrone. Le résultat de la tâche contient la liste des entités récupérées depuis la base de données.

Exceptions :

ArgumentNullException : Lancée lorsque la requête SQL est nulle ou vide.
Exemple d'Utilisation :

 ```
List<Product> products = await repository.GetFromRawSqlAsync<Product>("SELECT * FROM Products WHERE CategoryId = @p0", new object[] { 1 }, cancellationToken);
 ```
