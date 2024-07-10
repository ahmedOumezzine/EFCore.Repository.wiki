# Requêtes de lecture

## Introduction
Cette page documente les requêtes de lecture disponibles dans le projet EFCore.Repository.

## Exemple de requête simple
```csharp
public List<TEntity> GetAll<TEntity>() where TEntity : class
{
    return _context.Set<TEntity>().ToList();
}
