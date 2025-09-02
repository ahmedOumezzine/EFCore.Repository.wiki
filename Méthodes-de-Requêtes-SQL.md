# 🔍 Méthodes de Requêtes SQL dans le Repository

Cette page décrit les méthodes disponibles dans `SqlRepository` pour
exécuter des **requêtes SQL brutes** et des **commandes personnalisées**
directement sur la base de données.

> ⚠️ **Utilisation avancée** : Ces méthodes contournent EF Core Change
> Tracker. À utiliser avec précaution.
>
> ✅ **Cas d'usage typiques** : - Requêtes complexes non supportées par
> LINQ\
> - Bulk operations (INSERT/UPDATE/DELETE massifs)\
> - Procédures stockées\
> - Performances critiques

------------------------------------------------------------------------

## 🛠️ Méthodes de base

### 1. `ExecuteSqlCommandAsync(string sql, CancellationToken = default)`

Exécute une **commande SQL** (INSERT, UPDATE, DELETE, etc.) sans
paramètres.

#### Paramètres
|Nom   | Description  |
| ------------ | ------------ |
|  `sql`    | Requête SQL à exécuter.  |
|   `cancellationToken`  |    Jeton d'annulation optionnel. |
 

#### Retourne

-   `Task<int>` : Nombre de lignes affectées.

#### Exceptions
|Exception| Condition |
| ------------ | ------------ |
|   `ArgumentNullException`   |   Si `sql` est `null` ou vide.  |
 


#### Exemple

``` csharp
int rows = await repository.ExecuteSqlCommandAsync(
    "DELETE FROM Products WHERE Price < 50"
);
```

------------------------------------------------------------------------

### 2. `ExecuteSqlCommandAsync(string sql, params object[] parameters)`

Exécute une commande SQL avec paramètres positionnels.

#### Exemple

``` csharp
int rows = await repository.ExecuteSqlCommandAsync(
    "UPDATE Products SET Price = Price * {0} WHERE CategoryId = {1}",
    1.1m, 5
);
```

------------------------------------------------------------------------

### 3. `ExecuteSqlCommandAsync(string sql, IEnumerable<object> parameters, CancellationToken = default)`

Exécute une commande SQL avec liste de paramètres et annulation.

#### Exemple

``` csharp
var parameters = new object[] { 50, "Electronics" };
int rows = await repository.ExecuteSqlCommandAsync(
    "DELETE FROM Products WHERE Price < {0} AND Category = {1}",
    parameters,
    cancellationToken
);
```

------------------------------------------------------------------------

## 📥 Méthodes de requête (SELECT)

### 4. `GetFromRawSqlAsync<T>(string sql, CancellationToken = default)`

Exécute une requête `SELECT` et retourne une liste d'entités.

#### Exemple

``` csharp
var products = await repository.GetFromRawSqlAsync<Product>(
    "SELECT * FROM Products"
);
```

------------------------------------------------------------------------

### 5. `GetFromRawSqlAsync<T>(string sql, params object[] parameters)`

Exécute une requête avec paramètres positionnels.

``` csharp
var products = await repository.GetFromRawSqlAsync<Product>(
    "SELECT * FROM Products WHERE CategoryId = {0}", 1
);
```

------------------------------------------------------------------------

### 6. `GetFromRawSqlAsync<T>(string sql, IEnumerable<object> parameters, CancellationToken = default)`

Version complète avec liste de paramètres et annulation.

``` csharp
var products = await repository.GetFromRawSqlAsync<Product>(
    "SELECT * FROM Products WHERE Price BETWEEN {0} AND {1}",
    new[] { 10.0, 100.0 },
    cancellationToken
);
```

------------------------------------------------------------------------

### 7. `GetFromRawSqlAsync<T>(string sql, IEnumerable<DbParameter> parameters, CancellationToken = default)`

Supporte les paramètres nommés (ex: `@price`, `@category`).

#### Exemple (SQL Server)

``` csharp
var param1 = new SqlParameter("@min", 50);
var param2 = new SqlParameter("@max", 200);

var products = await repository.GetFromRawSqlAsync<Product>(
    "SELECT * FROM Products WHERE Price BETWEEN @min AND @max",
    new[] { param1, param2 }
);
```

------------------------------------------------------------------------

## 🚀 Méthodes avancées

### 8. `ExecuteScalarAsync<T>(string sql, IEnumerable<object> parameters = null, CancellationToken = default)`

Récupère une valeur unique (ex: COUNT, MAX, SUM).

``` csharp
int count = await repository.ExecuteScalarAsync<int>(
    "SELECT COUNT(*) FROM Products WHERE IsActive = 1"
);

decimal maxPrice = await repository.ExecuteScalarAsync<decimal>(
    "SELECT MAX(Price) FROM Products"
);
```

------------------------------------------------------------------------

### 9. `GetSingleFromSqlAsync<T>(string sql, IEnumerable<object> parameters = null, CancellationToken = default)`

Retourne un seul résultat ou `null`.

``` csharp
var topProduct = await repository.GetSingleFromSqlAsync<Product>(
    "SELECT TOP 1 * FROM Products ORDER BY Price DESC"
);
```

------------------------------------------------------------------------

### 10. `ExistsBySqlAsync(string sql, IEnumerable<object> parameters = null, CancellationToken = default)`

Vérifie si au moins une ligne correspond à la requête.

``` csharp
bool exists = await repository.ExistsBySqlAsync(
    "SELECT COUNT(*) FROM Products WHERE Name = {0}",
    new[] { "iPhone" }
);
```

------------------------------------------------------------------------

### 11. `ExecuteStoredProcedureAsync(string procedureName, IEnumerable<object> parameters = null, CancellationToken = default)`

Exécute une procédure stockée.

``` csharp
await repository.ExecuteStoredProcedureAsync(
    "UpdateProductStats",
    new object[] { 123 }
);
```

------------------------------------------------------------------------

### 12. `ExecuteInTransactionAsync(string sql, IEnumerable<object> parameters = null, CancellationToken = default)`

Exécute une commande SQL dans une transaction.

``` csharp
await repository.ExecuteInTransactionAsync(
    "UPDATE Accounts SET Balance = Balance - 100 WHERE Id = 1; " +
    "UPDATE Accounts SET Balance = Balance + 100 WHERE Id = 2;"
);
```

------------------------------------------------------------------------

## ⚠️ Bonnes pratiques et avertissements

-   ✅ Utilise des **paramètres** (`{0}`, `@param`) → évite les
    injections SQL\
-   ✅ Évite `string.Concat` ou interpolation directe → risques de
    sécurité\
-   ✅ Utilise `ExecuteScalarAsync` pour `COUNT`, `MAX`, etc. → plus
    performant que `GetFromRawSqlAsync`\
-   ✅ Préfère **LINQ** quand c'est possible → plus sûr et maintenable\
-   ✅ Teste toujours les requêtes SQL **en isolation** avant de les
    intégrer
