# Méthodes d'ajout

## Introduction
Cette page documente toutes les méthodes d'ajout disponibles dans le projet EFCore.Repository.

## Méthode `Add`
```csharp
public void Add<TEntity>(TEntity entity) where TEntity : class
{
    _context.Set<TEntity>().Add(entity);
}
